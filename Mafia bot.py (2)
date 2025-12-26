from flask import Flask
import threading
import telebot

app = Flask(__name__)

@app.route("/", methods=["GET"])
def home():
    return "salom bot ishlayapti", 200

# ======================================
# BOT
TOKEN = "8429952315:AAE9lq0XDej1rFL3VzdrXN4mTNA64nCEe_0"

bot = telebot.TeleBot(TOKEN)
# ======================================
# Botni kodlari
from telegram.ext import Updater, CommandHandler, CallbackContext
from telegram import Update, ChatMember
import random

TOKEN = "8429952315:AAE9lq0XDej1rFL3VzdrXN4mTNA64nCEe_0"

rooms = {}
roles = {}
game_started = {}
votes = {}
scores = {}

def start(update: Update, context: CallbackContext):
    update.message.reply_text(
        "Salom! Mafia o‘yin botiga xush kelibsiz!\n"
        "/create - xona yaratish\n"
        "/join <kod> - xonaga kirish\n"
        "/leave <kod> - xonadan chiqish\n"
        "/players <kod> - xonadagi o‘yinchilar\n"
        "/status <kod> - xona holati\n"
        "/startgame <kod> - o‘yinni boshlash\n"
        "/vote <ism> <kod> - ovoz berish\n"
        "/kick <foydalanuvchi> <kod> - admin foydalanuvchini chiqarish\n"
        "/reset <kod> - admin xonani tozalash\n"
        "/setroles <kod> <rollar> - admin rollarni belgilash\n"
        "/score <kod> - o‘yinning ballari\n"
        "/story <kod> - dramatik xabarlar"
    )

def create(update: Update, context: CallbackContext):
    code = str(random.randint(1000, 9999))
    while code in rooms:
        code = str(random.randint(1000, 9999))
    rooms[code] = []
    roles[code] = {}
    game_started[code] = False
    votes[code] = {}
    scores[code] = {"Mafia":0,"Citizen":0}
    update.message.reply_text("Xona yaratildi ✅\nKod: " + code)

def join(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /join <kod>")
        return
    code = context.args[0]
    if code not in rooms:
        update.message.reply_text("Bunday xona yo‘q ❌")
        return
    if len(rooms[code]) >= 15:
        update.message.reply_text("Xona to‘la ❌")
        return
    if game_started[code]:
        update.message.reply_text("O‘yin boshlandi ❌")
        return
    name = update.message.from_user.first_name
    user_id = update.message.from_user.id
    if user_id in [u[1] for u in rooms[code]]:
        update.message.reply_text("Siz allaqachon xonadasiz ❌")
        return
    rooms[code].append((name, user_id))
    update.message.reply_text(f"{name} xonaga qo‘shildi ✅ ({len(rooms[code])}/15)")

def leave(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /leave <kod>")
        return
    code = context.args[0]
    user_id = update.message.from_user.id
    if code not in rooms:
        update.message.reply_text("Xona topilmadi ❌")
        return
    for i, (name, uid) in enumerate(rooms[code]):
        if uid == user_id:
            rooms[code].pop(i)
            update.message.reply_text(f"{name} xonadan chiqdi ✅")
            return
    update.message.reply_text("Siz xonada emassiz ❌")

def players(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /players <kod>")
        return
    code = context.args[0]
    if code not in rooms:
        update.message.reply_text("Xona topilmadi ❌")
        return
    text = f"Xonada {len(rooms[code])} o‘yinchi:\n"
    for p in rooms[code]:
        text += "- " + p[0] + "\n"
    update.message.reply_text(text)

def status(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /status <kod>")
        return
    code = context.args[0]
    if code not in rooms:
        update.message.reply_text("Xona topilmadi ❌")
        return
    started = "Ha" if game_started[code] else "Yo‘q"
    update.message.reply_text(f"Xona holati:\nO‘yin boshlandi: {started}\nO‘yinchilar: {len(rooms[code])}/15")

def startgame(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /startgame <kod>")
        return
    code = context.args[0]
    if code not in rooms:
        update.message.reply_text("Xona topilmadi ❌")
        return
    if game_started[code]:
        update.message.reply_text("O‘yin boshlandi ❌")
        return
    if len(rooms[code]) < 4:
        update.message.reply_text("Kamida 4 o‘yinchi kerak ❌")
        return
    game_started[code] = True
    n = len(rooms[code])
    mafia_count = max(1, n // 4)
    roles_list = ["Mafia"] * mafia_count + ["Doctor", "Police"]
    roles_list += ["Citizen"] * (n - len(roles_list))
    random.shuffle(roles_list)
    for i, (name, user_id) in enumerate(rooms[code]):
        role = roles_list[i]
        roles[code][user_id] = role
        try:
            context.bot.send_message(chat_id=user_id, text=f"Sizning rolingiz: {role}")
        except:
            pass
    update.message.reply_text("O‘yin boshlandi ✅ Rollar maxfiy DM orqali yuborildi.")

def vote(update: Update, context: CallbackContext):
    if len(context.args) < 2:
        update.message.reply_text("Iltimos: /vote <ism> <kod>")
        return
    target_name = context.args[0]
    code = context.args[1]
    if code not in rooms:
        update.message.reply_text("Xona topilmadi ❌")
        return
    user_id = update.message.from_user.id
    if code not in votes:
        votes[code] = {}
    votes[code][user_id] = target_name
    update.message.reply_text(f"Siz {target_name} ga ovoz berdingiz ✅")

def kick(update: Update, context: CallbackContext):
    if len(context.args) < 2:
        update.message.reply_text("Iltimos: /kick <foydalanuvchi> <kod>")
        return
    target = context.args[0]
    code = context.args[1]
    user_id = update.message.from_user.id
    chat_member = context.bot.get_chat_member(update.effective_chat.id, user_id)
    if chat_member.status not in [ChatMember.ADMINISTRATOR, ChatMember.CREATOR]:
        update.message.reply_text("Faqat admin amalga oshirishi mumkin ❌")
        return
    for i, (name, uid) in enumerate(rooms[code]):
        if name == target:
            rooms[code].pop(i)
            update.message.reply_text(f"{target} xonadan chiqarildi ✅")
            return
    update.message.reply_text("Foydalanuvchi topilmadi ❌")

def reset(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /reset <kod>")
        return
    code = context.args[0]
    user_id = update.message.from_user.id
    chat_member = context.bot.get_chat_member(update.effective_chat.id, user_id)
    if chat_member.status not in [ChatMember.ADMINISTRATOR, ChatMember.CREATOR]:
        update.message.reply_text("Faqat admin amalga oshirishi mumkin ❌")
        return
    rooms[code] = []
    roles[code] = {}
    game_started[code] = False
    votes[code] = {}
    scores[code] = {"Mafia":0,"Citizen":0}
    update.message.reply_text("Xona tozalandi ✅")

def setroles(update: Update, context: CallbackContext):
    if len(context.args) < 2:
        update.message.reply_text("Iltimos: /setroles <kod> <rollar>")
        return
    code = context.args[0]
    new_roles = context.args[1:]
    user_id = update.message.from_user.id
    chat_member = context.bot.get_chat_member(update.effective_chat.id, user_id)
    if chat_member.status not in [ChatMember.ADMINISTRATOR, ChatMember.CREATOR]:
        update.message.reply_text("Faqat admin amalga oshirishi mumkin ❌")
        return
    n = len(rooms[code])
    roles_list = new_roles
    if len(roles_list) < n:
        roles_list += ["Citizen"] * (n - len(roles_list))
    random.shuffle(roles_list)
    for i, (name, uid) in enumerate(rooms[code]):
        roles[code][uid] = roles_list[i]
        try:
            context.bot.send_message(chat_id=uid, text=f"Sizning rolingiz: {roles_list[i]}")
        except:
            pass
    update.message.reply_text("Rollar yangilandi ✅")

def score(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /score <kod>")
        return
    code = context.args[0]
    if code not in scores:
        update.message.reply_text("Xona topilmadi ❌")
        return
    text = "Ballar:\n"
    for k, v in scores[code].items():
        text += f"{k}: {v}\n"
    update.message.reply_text(text)

def story(update: Update, context: CallbackContext):
    if len(context.args) == 0:
        update.message.reply_text("Kod kiriting: /story <kod>")
        return
    code = context.args[0]
    messages = [
        "Qorong‘ulik o‘rnak olmoqda...",
        "Mafiyalar o‘z ishlarini boshlashdi...",
        "Doktor hushyor bo‘lishi kerak...",
        "Politsiya kuzatishda...",
        "Shahar xavf ostida..."
    ]
    update.message.reply_text(random.choice(messages))

def main():
    updater = Updater(TOKEN, use_context=True, request_kwargs={'connect_timeout':20,'read_timeout':20})
    dp = updater.dispatcher
    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CommandHandler("create", create))
    dp.add_handler(CommandHandler("join", join))
    dp.add_handler(CommandHandler("leave", leave))
    dp.add_handler(CommandHandler("players", players))
    dp.add_handler(CommandHandler("status", status))
    dp.add_handler(CommandHandler("startgame", startgame))
    dp.add_handler(CommandHandler("vote", vote))
    dp.add_handler(CommandHandler("kick", kick))
    dp.add_handler(CommandHandler("reset", reset))
    dp.add_handler(CommandHandler("setroles", setroles))
    dp.add_handler(CommandHandler("score", score))
    dp.add_handler(CommandHandler("story", story))
    updater.start_polling()
    updater.idle()

main()
@bot.message_handler(commands=["start"])
def start(msg):
    bot.reply_to(msg, "Salom, bot ishlavotd!")

# ======================================
#  Botni va Serverni ishga tushrsh

def run_bot():
    bot.polling(non_stop=True)

if __name__ == "__main__":
    threading.Thread(target=run_bot).start()
    app.run(host="0.0.0.0", port=5000, debug=True)
