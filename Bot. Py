import os
import requests
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes
from datetime import date

TELEGRAM_TOKEN = os.getenv("TELEGRAM_TOKEN")
API_KEY = os.getenv("API_KEY")
HEADERS = {"x-apisports-key": API_KEY}
BASE_URL = "https://v3.football.api-sports.io"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("👋 Bienvenue sur Prono 15 !\n\nTape /prono pour recevoir 15 pronos réels du jour.")

async def prono(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("⏳ Je cherche les 15 matchs du jour...")
    try:
        today = date.today().isoformat()
        url = f"{BASE_URL}/fixtures?date={today}&status=NS"
        res = requests.get(url, headers=HEADERS, timeout=20).json()
        fixtures = res.get("response", [])[:15]
        if not fixtures:
            await update.message.reply_text("Pas de match aujourd'hui, reviens demain.")
            return
        msg = "🔥 *15 PRONOS DU JOUR* 🔥\n\n"
        for i, f in enumerate(fixtures, 1):
            home = f['teams']['home']['name']
            away = f['teams']['away']['name']
            league = f['league']['name']
            msg += f"{i}. {home} vs {away}\n🏆 {league}\n🎯 Prono : 1X (Domicile ou Nul)\n\n"
        msg += "Bonne chance 🍀"
        await update.message.reply_text(msg, parse_mode="Markdown")
    except Exception as e:
        await update.message.reply_text("Erreur, réessaie plus tard.")

if __name__ == "__main__":
    app = ApplicationBuilder().token(TELEGRAM_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("prono", prono))
    print("Bot lancé...")
    app.run_polling()
