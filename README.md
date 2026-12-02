import telebot

TOKEN = "8834376274:AAEyP9SdnlhBFoO2z4A74uvu803h0h8KC94"

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=['start'])
def start(message):
    bot.reply_to(message, "🎬 Kino bot ishga tushdi!\n\n✅ Host ishlayapti!")

print("🚀 KINO BOT ONLINE")

bot.infinity_polling()