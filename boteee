import logging
import asyncio
from aiogram import Bot, Dispatcher, F
from aiogram.types import Message, CallbackQuery, InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.client.default import DefaultBotProperties

API_TOKEN = "8162494405:AAGdX-u3fbCan1kPe9F1lyF4Vycdm2-0Q90"

# === Asosiy sozlamalar ===
GROUP_ID = -1001963547587   # Zakazlar chiqariladigan guruh
ADMINS = [5924446462, 7938530349]  # Admin IDlar
ALLOWED_CHANNELS = [-1002343988953]  # Ruxsat berilgan kanallar

# Zakazlarni vaqtincha xotirada saqlash
orders = {}
order_counter = 1

logging.basicConfig(level=logging.INFO)

# Botni ishga tushirish
bot = Bot(
    token=API_TOKEN,
    default=DefaultBotProperties(parse_mode="HTML")
)
dp = Dispatcher()


# === Kanal xabarlarini olish va guruhga yuborish ===
@dp.channel_post(F.text)
async def forward_from_channel(message: Message):
    global order_counter

    if message.chat.id not in ALLOWED_CHANNELS:
        return

    order_id = order_counter
    order_counter += 1

    # Yuboruvchi nomi
    if message.sender_chat:
        sender = message.sender_chat.title
    elif message.from_user:
        sender = message.from_user.full_name
    else:
        sender = "Noma’lum"

    group_name = message.chat.title or "Noma’lum kanal/guruh"

    # Guruh uchun qisqa matn
    group_text = (
        f"📦 Yangi zakaz\n\n"
        f"🆔 Zakaz ID: <b>{order_id}</b>\n\n"
        f"{message.text}"
    )

    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="🚖 Zakaz olish (0/2)", callback_data=f"zakaz_{order_id}")]
    ])

    sent = await bot.send_message(GROUP_ID, group_text, reply_markup=kb)

    # To‘liq tafsilotni haydovchiga yuborish uchun saqlaymiz
    orders[order_id] = {
        "msg_id": sent.message_id,
        "chat_id": sent.chat.id,
        "full_text": message.text,
        "sender": sender,
        "source": group_name,
        "drivers": [],
        "taken_by": None,
        "omadim_users": [],
        "status": "active"
    }


# === Haydovchi zakaz tugmasini bosganda ===
@dp.callback_query(F.data.startswith("zakaz_"))
async def driver_wants_order(callback: CallbackQuery):
    order_id = int(callback.data.split("_")[1])
    order = orders.get(order_id)

    if not order or order["status"] != "active":
        await callback.answer("❌ Bu zakaz mavjud emas yoki yopilgan.")
        return

    user_id = callback.from_user.id
    if user_id in order["drivers"]:
        await callback.answer("❌ Siz allaqachon qatnashyapsiz.")
        return

    if len(order["drivers"]) >= 2:
        await callback.answer("❌ Bu zakaz uchun faqat 2 ta odam qatnashishi mumkin.")
        return

    order["drivers"].append(user_id)

    # Guruhdagi tugmani yangilash
    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text=f"🚖 Zakaz olish ({len(order['drivers'])}/2)", callback_data=f"zakaz_{order_id}")]
    ])
    await bot.edit_message_reply_markup(order["chat_id"], order["msg_id"], reply_markup=kb)

    # Haydovchiga shaxsiy chatda to‘liq tafsilot yuborish
    kb_driver = InlineKeyboardMarkup(inline_keyboard=[
        [
            InlineKeyboardButton(text="✅ Oldim", callback_data=f"driver_oldim_{order_id}"),
            InlineKeyboardButton(text="❌ Omadim", callback_data=f"driver_omadim_{order_id}")
        ]
    ])

    driver_text = (
        f"🆔 Zakaz ID: <b>{order_id}</b>\n\n"
        f"👤 Yuboruvchi: {order['sender']}\n"
        f"📢 Manba: {order['source']}\n\n"
        f"{order['full_text']}"
    )

    await bot.send_message(user_id, driver_text, reply_markup=kb_driver)

    await callback.answer("✅ Sizga zakaz tafsilotlari yuborildi.")


# === Haydovchi "Oldim" tugmasi ===
@dp.callback_query(F.data.startswith("driver_oldim_"))
async def driver_oldim(callback: CallbackQuery):
    order_id = int(callback.data.split("_")[2])
    order = orders.get(order_id)
    user_id = callback.from_user.id

    if not order or order["status"] != "active":
        await callback.answer("❌ Bu zakaz allaqachon yopilgan.")
        return

    if user_id in order.get("omadim_users", []):
        await callback.answer("❌ Siz 'Omadim' bosgansiz, endi 'Oldim' bosolmaysiz.", show_alert=True)
        return

    order["status"] = "taken"
    order["taken_by"] = user_id

    text = f"📦 Zakaz #{order_id}\n\n✅ {callback.from_user.full_name} oldi"
    await bot.edit_message_text(text, order["chat_id"], order["msg_id"])

    await callback.answer("✅ Zakaz sizga biriktirildi.")


# === Haydovchi "Omadim" tugmasi ===
@dp.callback_query(F.data.startswith("driver_omadim_"))
async def driver_omadim(callback: CallbackQuery):
    order_id = int(callback.data.split("_")[2])
    order = orders.get(order_id)
    user_id = callback.from_user.id

    if not order or order["status"] != "active":
        await callback.answer("❌ Bu zakaz yopilgan.")
        return

    if user_id == order.get("taken_by"):
        await callback.answer("❌ Siz 'Oldim' bosgansiz, endi 'Omadim' bosolmaysiz.", show_alert=True)
        return

    if user_id not in order.get("omadim_users", []):
        order["omadim_users"].append(user_id)

    await callback.answer("❌ Siz bu zakazni rad etdingiz.")

    # Agar 2 ta odam ham rad etsa → adminlarga yuboriladi
    if len(order["omadim_users"]) >= 2 and not order["taken_by"]:
        kb_admin = InlineKeyboardMarkup(inline_keyboard=[
            [
                InlineKeyboardButton(text="✅ Oldim", callback_data=f"admin_oldim_{order_id}"),
                InlineKeyboardButton(text="❌ Bekor", callback_data=f"admin_bekor_{order_id}")
            ]
        ])
        for admin_id in ADMINS:
            try:
                await bot.send_message(
                    admin_id,
                    f"⚠️ Zakaz #{order_id} hech kim olmadi\n\n{order['full_text']}",
                    reply_markup=kb_admin
                )
            except:
                pass
        order["status"] = "to_admin"


# === Admin tugmalari ===
@dp.callback_query(F.data.startswith("admin_oldim_"))
async def admin_oldim(callback: CallbackQuery):
    order_id = int(callback.data.split("_")[2])
    order = orders.get(order_id)

    order["status"] = "taken"
    order["taken_by"] = callback.from_user.id

    text = f"📦 Zakaz #{order_id}\n\n✅ Admin {callback.from_user.full_name} oldi"
    await bot.edit_message_text(text, order["chat_id"], order["msg_id"])

    await callback.answer("✅ Siz admin sifatida zakazni oldingiz.")


@dp.callback_query(F.data.startswith("admin_bekor_"))
async def admin_bekor(callback: CallbackQuery):
    order_id = int(callback.data.split("_")[2])
    order = orders.get(order_id)

    order["status"] = "canceled"

    text = f"📦 Zakaz #{order_id}\n\n❌ Admin tomonidan bekor qilindi"
    await bot.edit_message_text(text, order["chat_id"], order["msg_id"])

    await callback.answer("❌ Zakaz bekor qilindi.")


# === Botni ishga tushirish ===
async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
