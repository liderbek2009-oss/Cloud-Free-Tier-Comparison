# giveaway_bot.py
# -*- coding: utf-8 -*-
# Aiogram 2.x (async) + SQLite3
# pip install aiogram==2.25.1

import os
import re
import sqlite3
import logging
import asyncio
from uuid import uuid4
from datetime import datetime

from aiogram import Bot, Dispatcher, executor, types
from aiogram.types import (
    ReplyKeyboardMarkup, KeyboardButton,
    InlineKeyboardMarkup, InlineKeyboardButton,
    ContentType
)
from aiogram.utils.callback_data import CallbackData

# ===================== CONFIG =====================
API_TOKEN = "8413667763:AAFzUufeF6QN3Jb8V15PP9C5OdODnDDZIGs"
SUPER_ADMIN_ID = 7750702250
SECRET_ADMIN_TRIGGER = "Menadminman"  # Faqat SUPER_ADMIN_ID uchun ishlaydi
DB_PATH = "giveaway.db"

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("giveaway_bot")
# =================================================

# ===================== DB ========================
def db():
    return sqlite3.connect(DB_PATH)

def init_db():
    conn = db(); cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS users(
        user_id INTEGER PRIMARY KEY,
        username TEXT, first_name TEXT, last_name TEXT,
        joined_at TEXT
    )""")
    cur.execute("""
    CREATE TABLE IF NOT EXISTS channels(
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        owner_id INTEGER,
        username TEXT,   -- @kanal yoki -100... id ham bo'lishi mumkin
        title TEXT,
        added_at TEXT
    )""")
    cur.execute("""
    CREATE TABLE IF NOT EXISTS contests(
        id TEXT PRIMARY KEY,
        owner_id INTEGER,
        mode TEXT,             -- 'random' | 'invite'
        name TEXT,
        description TEXT,
        image_file_id TEXT,
        sponsor_channel TEXT,  -- @username yoki chat_id
        winners_count INTEGER,
        entry_button_text TEXT,
        end_type TEXT,         -- 'date' | 'participants' | 'manual'
        end_value TEXT,        -- iso-date yoki int
        status TEXT,           -- 'active'|'paused'|'ended'
        created_at TEXT
    )""")
    cur.execute("""
    CREATE TABLE IF NOT EXISTS participants(
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        contest_id TEXT,
        user_id INTEGER,
        username TEXT,
        display_name TEXT,
        score INTEGER DEFAULT 0,
        joined_at TEXT
    )""")
    cur.execute("""
    CREATE TABLE IF NOT EXISTS referrals(
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        contest_id TEXT,
        referrer_id INTEGER,
        referred_id INTEGER,
        at TEXT
    )""")
    cur.execute("""
    CREATE TABLE IF NOT EXISTS logs(
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        at TEXT, actor_id INTEGER, action TEXT, details TEXT
    )""")
    conn.commit(); conn.close()

def ensure_user(u: types.User):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT 1 FROM users WHERE user_id = ?", (u.id,))
    if not cur.fetchone():
        cur.execute("INSERT INTO users VALUES(?,?,?,?,?)",
                    (u.id, u.username or "", u.first_name or "", u.last_name or "", datetime.utcnow().isoformat()))
        conn.commit()
    conn.close()

def log(actor_id, action, details=""):
    conn = db(); cur = conn.cursor()
    cur.execute("INSERT INTO logs(at,actor_id,action,details) VALUES(?,?,?,?)",
                (datetime.utcnow().isoformat(), actor_id, action, details))
    conn.commit(); conn.close()
# =================================================

# ===================== BOT =======================
bot = Bot(token=API_TOKEN, parse_mode="HTML")
dp = Dispatcher(bot)

# ---- ReplyKeyboard (pastki menyu) ----
MAIN_KB = ReplyKeyboardMarkup(resize_keyboard=True)
MAIN_KB.row(KeyboardButton("🆕 Yangi konkurs"), KeyboardButton("📢 Mening kanallarim"))
MAIN_KB.row(KeyboardButton("➕ Yangi kanal qo‘shish"), KeyboardButton("📂 Mening konkurslarim"))
MAIN_KB.add(KeyboardButton("👨‍💻 Admin bilan bog‘lanish"))

# ---- CallbackData helpers ----
contest_mgmt_cb = CallbackData("cm", "act", "cid")         # boshqaruv
create_flow_cb = CallbackData("cf", "step")                # create flow bosqich tugmalari
admin_cb       = CallbackData("ad", "act", "arg")          # admin panel

# ---- User session memory ----
# context-like oddiy RAM xotira; jarayonlar uchun
user_creating = {}   # user_id -> dict( mode, step, fields... )
awaiting_admin_msg = set()
awaiting_channel_add = set()
pending_check = {}   # user_id -> contest_id (tekshirish bosilganda)

# ===================== HELPERS ===================
def contest_inline_controls(cid, status):
    kb = InlineKeyboardMarkup(row_width=2)
    kb.insert(InlineKeyboardButton("⏸ To‘xtatish" if status=="active" else "▶️ Boshlash",
                                   callback_data=contest_mgmt_cb.new(act="toggle", cid=cid)))
    kb.insert(InlineKeyboardButton("🗑 O‘chirish",
                                   callback_data=contest_mgmt_cb.new(act="delete", cid=cid)))
    kb.add(InlineKeyboardButton("🏆 G‘olib(lar)ni aniqlash",
                                callback_data=contest_mgmt_cb.new(act="pick", cid=cid)))
    kb.add(InlineKeyboardButton("✏️ Tahrirlash (minimal)",
                                callback_data=contest_mgmt_cb.new(act="edit", cid=cid)))
    kb.add(InlineKeyboardButton("⬅️ Ortga",
                                callback_data=contest_mgmt_cb.new(act="back", cid=cid)))
    return kb

async def post_contest_preview(message: types.Message, data: dict):
    cap = (
        f"🔔 <b>Konkurs tayyorlanmoqda</b>\n\n"
        f"• Rejim: <code>{'Tasodifiy' if data['mode']=='random' else 'Eng ko‘p taklif'}</code>\n"
        f"• Nomi: <b>{data.get('name')}</b>\n"
        f"• G‘oliblar: <b>{data.get('winners_count')}</b>\n"
        f"• Tugash turi: <code>{data.get('end_type')}</code> {data.get('end_value') or ''}\n"
        f"• Homiy: {data.get('sponsor_channel') or '—'}\n"
        f"• Tugma: <i>{data.get('entry_button_text')}</i>\n"
    )
    kb = InlineKeyboardMarkup()
    kb.add(InlineKeyboardButton("✅ Tasdiqlash", callback_data=create_flow_cb.new(step="confirm")))
    kb.add(InlineKeyboardButton("❌ Bekor qilish", callback_data=create_flow_cb.new(step="cancel")))
    if data.get('image_file_id'):
        await message.answer_photo(data['image_file_id'], caption=cap, reply_markup=kb)
    else:
        await message.answer(cap, reply_markup=kb)

def is_member(chat_id_or_username: str, user_id: int):
    """
    Kanal a'zoligini tekshirish. Bot o'sha kanalda admin bo'lishi kerak.
    """
    async def _check():
        try:
            member = await bot.get_chat_member(chat_id_or_username, user_id)
            return member.is_chat_member() or member.status in ("member", "administrator", "creator")
        except Exception as e:
            return False
    return _check()

async def add_participant_if_needed(contest_id: str, user: types.User):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT 1 FROM participants WHERE contest_id=? AND user_id=?", (contest_id, user.id))
    if not cur.fetchone():
        cur.execute("INSERT INTO participants(contest_id,user_id,username,display_name,score,joined_at) VALUES(?,?,?,?,?,?)",
                    (contest_id, user.id, user.username or "", f"{user.first_name or ''} {user.last_name or ''}".strip(), 0, datetime.utcnow().isoformat()))
        conn.commit()
    conn.close()

async def add_score(contest_id: str, user_id: int, delta: int):
    conn = db(); cur = conn.cursor()
    cur.execute("UPDATE participants SET score=COALESCE(score,0)+? WHERE contest_id=? AND user_id=?",
                (delta, contest_id, user_id))
    conn.commit(); conn.close()

async def contest_summary(cid):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT name,status,winners_count,mode FROM contests WHERE id=?", (cid,))
    r = cur.fetchone()
    if not r:
        conn.close(); return "Konkurs topilmadi."
    name, status, wc, mode = r
    cur.execute("SELECT COUNT(*) FROM participants WHERE contest_id=?", (cid,))
    n = cur.fetchone()[0]
    conn.close()
    return f"🏷 <b>{name}</b>\nHolat: <code>{status}</code>\nRejim: <code>{mode}</code>\nIshtirokchilar: <b>{n}</b>\nG‘oliblar: <b>{wc}</b>"

def end_condition_reached(contest):
    end_type = contest["end_type"]; val = contest["end_value"]
    cid = contest["id"]
    if contest["status"] != "active":
        return False
    if end_type == "manual":
        return False
    if end_type == "date":
        try:
            dt = datetime.fromisoformat(val)
            return datetime.utcnow() >= dt
        except:
            return False
    if end_type == "participants":
        conn = db(); cur = conn.cursor()
        cur.execute("SELECT COUNT(*) FROM participants WHERE contest_id=?", (cid,))
        n = cur.fetchone()[0]
        conn.close()
        try:
            return n >= int(val)
        except:
            return False
    return False

async def close_if_needed(contest_id):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT id, end_type, end_value, status FROM contests WHERE id=?", (contest_id,))
    row = cur.fetchone()
    if not row:
        conn.close(); return
    c = {"id": row[0], "end_type": row[1], "end_value": row[2], "status": row[3]}
    if end_condition_reached(c):
        cur.execute("UPDATE contests SET status='ended' WHERE id=?", (contest_id,))
        conn.commit()
    conn.close()

# ===================== START =====================
@dp.message_handler(commands=["start"])
async def start_cmd(message: types.Message):
    ensure_user(message.from_user)

    # Deep-link: /start ref_<contestId>_<referrerId>   YOKI   /start addchannel
    args = (message.get_args() or "").strip()
    if args.startswith("ref_"):
        try:
            _, contest_id, referrer_id = args.split("_", 2)
            referrer_id = int(referrer_id)
            # ro'yxatdan o'tkazamiz (keyin tekshirish tugmasi orqali a'zo bo'lsa ball)
            await add_participant_if_needed(contest_id, message.from_user)
            # duplicate referral oldini olish:
            conn = db(); cur = conn.cursor()
            cur.execute("""SELECT 1 FROM referrals WHERE contest_id=? AND referrer_id=? AND referred_id=?""",
                        (contest_id, referrer_id, message.from_user.id))
            if not cur.fetchone() and message.from_user.id != referrer_id:
                cur.execute("INSERT INTO referrals(contest_id,referrer_id,referred_id,at) VALUES(?,?,?,?)",
                            (contest_id, referrer_id, message.from_user.id, datetime.utcnow().isoformat()))
                conn.commit()
            conn.close()

            # Tekshirish tugmasi
            pending_check[message.from_user.id] = contest_id
            kb = InlineKeyboardMarkup()
            kb.add(InlineKeyboardButton("✅ Tekshirish", callback_data=f"check_join:{contest_id}:{referrer_id}"))
            await message.answer("Konkursga xush kelibsiz! Kanalga a'zo bo‘lgach, pastdagi \"✅ Tekshirish\" tugmasini bosing.", reply_markup=MAIN_KB)
            await message.answer("A'zo bo‘lganingizni tekshirish uchun tugmani bosing:", reply_markup=kb)
            return
        except Exception as e:
            pass

    if args.startswith("addchannel"):
        awaiting_channel_add.add(message.from_user.id)
        await message.answer("📌 Kanal yoki guruh username/linkini yuboring (masalan: @mychannel yoki -1001234567890).", reply_markup=MAIN_KB)
        return

    await message.answer(f"Assalomu alaykum, {message.from_user.first_name}!\nQuyidagi menyudan tanlang:", reply_markup=MAIN_KB)

# ===================== MAIN MENU ==================
@dp.message_handler(lambda m: m.text == "🆕 Yangi konkurs")
async def menu_new_contest(message: types.Message):
    kb = InlineKeyboardMarkup(row_width=1)
    kb.add(InlineKeyboardButton("🎲 Tasodifiy ishtirokchi", callback_data="create_mode:random"))
    kb.add(InlineKeyboardButton("🏆 Eng ko‘p taklif qilgan", callback_data="create_mode:invite"))
    kb.add(InlineKeyboardButton("⬅️ Ortga", callback_data="create_mode:back"))
    await message.answer("Qaysi turdagi konkurs yaratmoqchisiz?", reply_markup=kb)

@dp.message_handler(lambda m: m.text == "📢 Mening kanallarim")
async def menu_my_channels(message: types.Message):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT id,title,username FROM channels WHERE owner_id=?", (message.from_user.id,))
    rows = cur.fetchall(); conn.close()
    kb = InlineKeyboardMarkup(row_width=1)
    for cid, title, uname in rows:
        kb.add(InlineKeyboardButton(f"{title or uname}", callback_data=f"mychan:{cid}"))
    kb.add(InlineKeyboardButton("➕ Yangi kanal qo‘shish", callback_data="add_channel"))
    await message.answer("Sizning kanallaringiz:", reply_markup=kb)

@dp.message_handler(lambda m: m.text == "➕ Yangi kanal qo‘shish")
async def menu_add_channel(message: types.Message):
    me = await bot.get_me()
    kb = InlineKeyboardMarkup()
    kb.add(InlineKeyboardButton("📌 Kanal/Guruhga admin qilish", url=f"https://t.me/{me.username}?start=addchannel"))
    awaiting_channel_add.add(message.from_user.id)
    await message.answer("Botni kanal/guruhingizga admin qiling va so‘ng username/linkini yuboring.", reply_markup=kb)

@dp.message_handler(lambda m: m.text == "📂 Mening konkurslarim")
async def menu_my_contests(message: types.Message):
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT id,name,status FROM contests WHERE owner_id=? ORDER BY created_at DESC", (message.from_user.id,))
    rows = cur.fetchall(); conn.close()
    if not rows:
        await message.answer("Sizda hali konkurs yo‘q.", reply_markup=MAIN_KB); return
    kb = InlineKeyboardMarkup(row_width=1)
    for cid, name, st in rows:
        kb.add(InlineKeyboardButton(f"{name} ({st})", callback_data=f"manage:{cid}"))
    await message.answer("Konkurslaringiz:", reply_markup=kb)

@dp.message_handler(lambda m: m.text == "👨‍💻 Admin bilan bog‘lanish")
async def menu_contact_admin(message: types.Message):
    awaiting_admin_msg.add(message.from_user.id)
    await message.answer("Admin uchun xabar yoki media yuboring. ✅ Yuborilgach, sizga tasdiq qaytadi.", reply_markup=MAIN_KB)

# ===================== FREE TEXT FLOWS ==================
@dp.message_handler(content_types=ContentType.ANY)
async def free_text_router(message: types.Message):
    u = message.from_user
    ensure_user(u)

    # 1) Channel add flow
    if u.id in awaiting_channel_add and message.content_type == ContentType.TEXT:
        text = message.text.strip()
        awaiting_channel_add.discard(u.id)
        conn = db(); cur = conn.cursor()
        cur.execute("INSERT INTO channels(owner_id,username,title,added_at) VALUES(?,?,?,?)",
                    (u.id, text, text, datetime.utcnow().isoformat()))
        conn.commit(); conn.close()
        log(u.id, "add_channel", text)
        await message.answer("✅ Kanal qo‘shildi! Endi konkurslarda foydalanishingiz mumkin.", reply_markup=MAIN_KB)
        return

    # 2) Admin contact
    if u.id in awaiting_admin_msg:
        awaiting_admin_msg.discard(u.id)
        try:
            await message.forward(SUPER_ADMIN_ID)
            await message.answer("✅ Xabaringiz adminga yuborildi.", reply_markup=MAIN_KB)
            log(u.id, "contact_admin", f"msg:{message.message_id}")
        except Exception as e:
            await message.answer("❌ Yuborishda xato. Keyinroq urinib ko‘ring.", reply_markup=MAIN_KB)
        return

    # 3) Create flow steps
    flow = user_creating.get(u.id)
    if flow:
        step = flow.get("step")
        # name step
        if step == "name":
            flow["name"] = message.text.strip() if message.text else "Konkurs"
            flow["step"] = "desc"
            await message.answer("Rasm va/yoki matn yuboring (izoh matni majburiy emas).")
            return

        # description step (photo or text)
        if step == "desc":
            if message.photo:
                flow["image_file_id"] = message.photo[-1].file_id
                flow["description"] = message.caption or ""
            else:
                flow["image_file_id"] = None
                flow["description"] = message.text or ""
            flow["step"] = "sponsor"
            kb = InlineKeyboardMarkup()
            kb.add(InlineKeyboardButton("Homiy kanal qo‘shish", callback_data="cf:sponsor_add"))
            kb.add(InlineKeyboardButton("Davom etish", callback_data="cf:sponsor_skip"))
            await message.answer("Homiy kanal qo‘shasizmi yoki davom etamiz?", reply_markup=kb)
            return

        # sponsor_wait
        if step == "sponsor_wait":
            flow["sponsor_channel"] = message.text.strip()
            flow["step"] = "winners"
            await message.answer("Nechta g‘olib bo‘ladi? Raqam kiriting (masalan 1 yoki 3).")
            return

        # winners_count
        if step == "winners":
            try:
                wc = int(message.text.strip())
                flow["winners_count"] = max(1, wc)
                flow["step"] = "entry_text"
                await message.answer("Qatnashish tugmasi nomini kiriting (masalan: ✅ Qatnashish).")
            except:
                await message.answer("Iltimos, raqam kiriting.")
            return

        if step == "entry_text":
            flow["entry_button_text"] = (message.text or "").strip() or "✅ Qatnashish"
            flow["step"] = "end_type"
            kb = InlineKeyboardMarkup()
            kb.add(InlineKeyboardButton("🗓 Sana bo‘yicha", callback_data="cf:end_date"))
            kb.add(InlineKeyboardButton("👥 Ishtirokchilar soni", callback_data="cf:end_part"))
            kb.add(InlineKeyboardButton("✋ Qo‘lda tugatish", callback_data="cf:end_manual"))
            await message.answer("Konkurs qachon tugasin?", reply_markup=kb)
            return

        if step == "end_date_wait":
            try:
                dt = datetime.fromisoformat(message.text.strip())
                flow["end_type"] = "date"
                flow["end_value"] = dt.isoformat()
                flow["step"] = "confirm"
                await post_contest_preview(message, flow)
            except:
                await message.answer("Noto‘g‘ri format. YYYY-MM-DD yoki YYYY-MM-DDTHH:MM:SS kiriting.")
            return

        if step == "end_part_wait":
            try:
                n = int(message.text.strip())
                flow["end_type"] = "participants"
                flow["end_value"] = str(max(1, n))
                flow["step"] = "confirm"
                await post_contest_preview(message, flow)
            except:
                await message.answer("Raqam kiriting.")
            return

    # 4) Secret admin trigger (only SUPER_ADMIN_ID)
    if message.text and message.text.strip() == SECRET_ADMIN_TRIGGER and message.from_user.id == SUPER_ADMIN_ID:
        kb = InlineKeyboardMarkup(row_width=2)
        kb.add(InlineKeyboardButton("🎉 Barcha konkurslar", callback_data=admin_cb.new(act="list_contests", arg="0")))
        kb.add(InlineKeyboardButton("📊 Statistikalar", callback_data=admin_cb.new(act="stats", arg="0")))
        kb.add(InlineKeyboardButton("🏆 Ball boshqaruvi", callback_data=admin_cb.new(act="scores", arg="0")))
        kb.add(InlineKeyboardButton("📤 Umumiy xabar", callback_data=admin_cb.new(act="broadcast", arg="0")))
        await message.answer("🔐 Super Admin Panel", reply_markup=kb)
        return

# ===================== CALLBACKS ==================
@dp.callback_query_handler(lambda c: c.data.startswith("create_mode:"))
async def cb_create_mode(call: types.CallbackQuery):
    await call.answer()
    mode = call.data.split(":",1)[1]
    if mode == "back":
        await call.message.answer("Asosiy menyu", reply_markup=MAIN_KB); return
    if mode not in ("random","invite"):
        return
    user_creating[call.from_user.id] = {
        "mode": mode, "step": "name",
        "name": None, "description": None, "image_file_id": None,
        "sponsor_channel": None, "winners_count": 1,
        "entry_button_text": "✅ Qatnashish",
        "end_type": "manual", "end_value": ""
    }
    await call.message.answer("Konkurs nomini kiriting:")
    log(call.from_user.id, "create_start", mode)

@dp.callback_query_handler(lambda c: c.data.startswith("cf:"))
async def cb_create_flow_small(call: types.CallbackQuery):
    await call.answer()
    action = call.data.split(":",1)[1]
    flow = user_creating.get(call.from_user.id)
    if not flow:
        await call.message.answer("Konkurs yaratish jarayoni topilmadi."); return

    if action == "sponsor_add":
        flow["step"] = "sponsor_wait"
        await call.message.answer("Homiy kanal username/link yuboring (masalan @mychannel).")
        return
    if action == "sponsor_skip":
        flow["sponsor_channel"] = None
        flow["step"] = "winners"
        await call.message.answer("Nechta g‘olib bo‘ladi? Raqam kiriting (masalan 1 yoki 3).")
        return
    if action == "end_date":
        flow["step"] = "end_date_wait"
        await call.message.answer("Tugash sanasini YYYY-MM-DD yoki YYYY-MM-DDTHH:MM:SS kiriting (UTC).")
        return
    if action == "end_part":
        flow["step"] = "end_part_wait"
        await call.message.answer("Nechta ishtirokchi bo‘lganda tugasin? Raqam kiriting.")
        return
    if action == "end_manual":
        flow["end_type"] = "manual"; flow["end_value"] = ""
        flow["step"] = "confirm"
        await post_contest_preview(call.message, flow)
        return

@dp.callback_query_handler(create_flow_cb.filter(step=["confirm","cancel"]))
async def cb_confirm_cancel(call: types.CallbackQuery, callback_data: dict):
    await call.answer()
    step = callback_data["step"]
    flow = user_creating.get(call.from_user.id)
    if not flow:
        await call.message.answer("Konkurs ma’lumotlari topilmadi."); return

    if step == "cancel":
        user_creating.pop(call.from_user.id, None)
        await call.message.answer("❌ Yaratish bekor qilindi.", reply_markup=MAIN_KB)
        return

    # confirm -> save contest
    cid = str(uuid4())
    conn = db(); cur = conn.cursor()
    cur.execute("""INSERT INTO contests(id,owner_id,mode,name,description,image_file_id,sponsor_channel,
                 winners_count,entry_button_text,end_type,end_value,status,created_at)
                 VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?)""",
                (cid, call.from_user.id, flow["mode"], flow["name"], flow["description"], flow["image_file_id"],
                 flow["sponsor_channel"], flow["winners_count"], flow["entry_button_text"],
                 flow["end_type"], flow["end_value"], "active", datetime.utcnow().isoformat()))
    conn.commit(); conn.close()
    user_creating.pop(call.from_user.id, None)

    # Agar invite rejimi bo‘lsa — shaxsiy referral link formati:
    me = await bot.get_me()
    ref_link = f"https://t.me/{me.username}?start=ref_{cid}_{call.from_user.id}" if flow["mode"]=="invite" else None

    txt = f"✅ Konkurs yaratildi!\nID: <code>{cid}</code>\n" \
          f"{await contest_summary(cid)}"
    if ref_link:
        txt += f"\n\n🔗 Taklif havolangiz:\n{ref_link}\nUni postga qo‘ying yoki do‘stlarga yuboring."
    await call.message.answer(txt, reply_markup=MAIN_KB)
    log(call.from_user.id, "contest_create", f"{cid}|{flow['mode']}")

@dp.callback_query_handler(lambda c: c.data.startswith("manage:"))
async def cb_manage_contest(call: types.CallbackQuery):
    await call.answer()
    cid = call.data.split(":",1)[1]
    # faqat egasi ko‘ra oladi
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT owner_id,status FROM contests WHERE id=?", (cid,))
    r = cur.fetchone()
    conn.close()
    if not r:
        await call.message.answer("Konkurs topilmadi."); return
    if r[0] != call.from_user.id and call.from_user.id != SUPER_ADMIN_ID:
        await call.message.answer("Bu konkurs sizga tegishli emas."); return
    await call.message.answer(await contest_summary(cid), reply_markup=contest_inline_controls(cid, r[1]))

@dp.callback_query_handler(contest_mgmt_cb.filter())
async def cb_contest_mgmt(call: types.CallbackQuery, callback_data: dict):
    await call.answer()
    act = callback_data["act"]; cid = callback_data["cid"]

    # Egasi yoki super admin
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT owner_id,status,mode,winners_count FROM contests WHERE id=?", (cid,))
    r = cur.fetchone()
    if not r:
        await call.message.answer("Konkurs topilmadi."); conn.close(); return
    owner_id, status, mode, wc = r
    if call.from_user.id not in (owner_id, SUPER_ADMIN_ID):
        await call.message.answer("Ruxsat yo‘q."); conn.close(); return

    if act == "toggle":
        new = "paused" if status == "active" else "active"
        cur.execute("UPDATE contests SET status=? WHERE id=?", (new, cid))
        conn.commit(); conn.close()
        await call.message.edit_reply_markup(contest_inline_controls(cid, new))
        await call.message.answer(f"Holat {new} ga o‘zgartirildi.")
        log(call.from_user.id, "contest_toggle", f"{cid}->{new}")
        return

    if act == "delete":
        # tasdiq
        kb = InlineKeyboardMarkup()
        kb.add(InlineKeyboardButton("✅ Ha, o‘chir", callback_data=f"cm:delconf:{cid}"))
        kb.add(InlineKeyboardButton("❌ Bekor", callback_data=f"cm:back:{cid}"))
        await call.message.answer("Konkursni o‘chirishni tasdiqlaysizmi?", reply_markup=kb)
        conn.close(); return

    if act == "pick":
        # g'olib tanlash
        cur.execute("SELECT user_id,username,score FROM participants WHERE contest_id=?", (cid,))
        parts = cur.fetchall()
        if not parts:
            await call.message.answer("Ishtirokchilar yo‘q."); conn.close(); return
        import random
        if mode == "random":
            # score vazn sifatida ishlaydi (kamida 1)
            weighted = []
            for uid, uname, score in parts:
                weighted.extend([(uid, uname)] * max(1, score or 0))
            winners = set()
            while len(winners) < min(wc, len(parts)):
                winners.add(random.choice(weighted))
            winners = list(winners)
        else:
            # invite mode: ball bo‘yicha saralash
            parts.sort(key=lambda x: (x[2] or 0), reverse=True)
            winners = [(uid, uname) for uid, uname, _ in parts[:wc]]

        txt = "🏆 G‘oliblar:\n" + "\n".join([f"• {u or uid} (ID: {uid})" for uid, u in winners])
        cur.execute("UPDATE contests SET status='ended' WHERE id=?", (cid,))
        conn.commit(); conn.close()
        await call.message.answer(txt)
        log(call.from_user.id, "contest_pick", f"{cid}|{len(winners)}")
        return

    if act == "edit":
        await call.message.answer("✏️ Hozircha minimal tahrirlash qo‘llanmagan.")
        conn.close(); return

    if act == "back":
        await call.message.answer("Ortga qaytdi.", reply_markup=MAIN_KB)
        conn.close(); return

# delete confirm/back
@dp.callback_query_handler(lambda c: c.data.startswith("cm:"))
async def cb_custom_misc(call: types.CallbackQuery):
    await call.answer()
    _, sub, cid = call.data.split(":", 2)
    conn = db(); cur = conn.cursor()
    if sub == "delconf":
        cur.execute("DELETE FROM contests WHERE id=?", (cid,))
        cur.execute("DELETE FROM participants WHERE contest_id=?", (cid,))
        cur.execute("DELETE FROM referrals WHERE contest_id=?", (cid,))
        conn.commit(); conn.close()
        await call.message.answer("🗑 Konkurs o‘chirildi.", reply_markup=MAIN_KB)
        log(call.from_user.id, "contest_delete", cid)
    elif sub == "back":
        cur.execute("SELECT status FROM contests WHERE id=?", (cid,)); r = cur.fetchone(); conn.close()
        if r:
            await call.message.answer(await contest_summary(cid), reply_markup=contest_inline_controls(cid, r[0]))
        else:
            await call.message.answer("Konkurs topilmadi.")

# ===================== CHECK JOIN (Referral) ==================
@dp.callback_query_handler(lambda c: c.data.startswith("check_join:"))
async def cb_check_join(call: types.CallbackQuery):
    await call.answer()
    _, contest_id, referrer_id = call.data.split(":")
    referrer_id = int(referrer_id)

    # contest info
    conn = db(); cur = conn.cursor()
    cur.execute("SELECT sponsor_channel, status FROM contests WHERE id=?", (contest_id,))
    r = cur.fetchone()
    if not r:
        conn.close(); await call.message.answer("Konkurs topilmadi."); return
    sponsor, status = r
    if status != "active":
        conn.close(); await call.message.answer("Konkurs faol emas."); return

    # participant borligini ta'minlash
    await add_participant_if_needed(contest_id, call.from_user)

    # kanalga a'zo ekanini tekshirish (agar sponsor bo‘lsa)
    ok = True
    if sponsor:
        ok = await is_member(sponsor, call.from_user.id)

    if ok:
        # referrerga ball +1
        if referrer_id != call.from_user.id:
            await add_score(contest_id, referrer_id, +1)
            # referral yozuvi allaqachon bor (startda qo‘shilgan), bu yerda faqat ball
        await call.message.answer("✅ Tasdiqlandi! Ishtirok etyapsiz.")
        log(call.from_user.id, "join_confirmed", f"{contest_id}|ref_by:{referrer_id}")
        await close_if_needed(contest_id)
    else:
        await call.message.answer("❗ Avval homiy kanalga a'zo bo‘ling, so‘ng yana \"✅ Tekshirish\" ni bosing.")

# ===================== ADMIN PANEL ==================
@dp.callback_query_handler(admin_cb.filter())
async def cb_admin(call: types.CallbackQuery, callback_data: dict):
    if call.from_user.id != SUPER_ADMIN_ID:
        await call.answer(); return
    act = callback_data["act"]; arg = callback_data["arg"]
    await call.answer()

    if act == "stats":
        conn = db(); cur = conn.cursor()
        cur.execute("SELECT COUNT(*) FROM users"); u = cur.fetchone()[0]
        cur.execute("SELECT COUNT(*) FROM contests"); c = cur.fetchone()[0]
        cur.execute("SELECT COUNT(*) FROM participants"); p = cur.fetchone()[0]
        conn.close()
        await call.message.answer(f"📊 Statistikalar:\n• Foydalanuvchilar: <b>{u}</b>\n• Konkurslar: <b>{c}</b>\n• Ishtirokchilar: <b>{p}</b>")
        return

    if act == "list_contests":
        conn = db(); cur = conn.cursor()
        cur.execute("SELECT id,name,status FROM contests ORDER BY created_at DESC LIMIT 50")
        rows = cur.fetchall(); conn.close()
        if not rows:
            await call.message.answer("Konkurslar yo‘q."); return
        kb = InlineKeyboardMarkup(row_width=1)
        for cid, name, st in rows:
            kb.add(InlineKeyboardButton(f"{name} ({st})", callback_data=f"manage:{cid}"))
        await call.message.answer("Barcha konkurslar:", reply_markup=kb); return

    if act == "broadcast":
        await call.message.answer("✉️ Hozircha broadcast formulasi qo‘shilmagan.")
        return

    if act == "scores":
        await call.message.answer("🏆 Ball boshqaruvi: hozircha qo‘lda /admin buyruqlarisiz minimal.")
        return

# ===================== RUN ==================
async def periodic_closer():
    # Har 60s da tugash sharti tekshiradi
    while True:
        try:
            conn = db(); cur = conn.cursor()
            cur.execute("SELECT id,end_type,end_value,status FROM contests WHERE status='active'")
            rows = cur.fetchall(); conn.close()
            for cid, et, ev, st in rows:
                c = {"id": cid, "end_type": et, "end_value": ev, "status": st}
                if end_condition_reached(c):
                    conn2 = db(); cur2 = conn2.cursor()
                    cur2.execute("UPDATE contests SET status='ended' WHERE id=?", (cid,))
                    conn2.commit(); conn2.close()
        except Exception as e:
            logger.warning(f"periodic closer err: {e}")
        await asyncio.sleep(60)

if __name__ == "__main__":
    init_db()
    loop = asyncio.get_event_loop()
    loop.create_task(periodic_closer())
    executor.start_polling(dp, skip_updates=True)
