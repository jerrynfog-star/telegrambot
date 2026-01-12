# Deploy Flash USDT Bot to Railway.app

## Prerequisites
- GitHub account
- Railway.app account (sign up at railway.app)
- Your bot files ready

## Step-by-Step Deployment

### 1. Create GitHub Repository

1. Go to https://github.com/new
2. Create a new repository (e.g., "flash-usdt-bot")
3. Keep it **Private** (recommended)
4. Don't initialize with README (you already have files)

### 2. Push Code to GitHub

Open PowerShell in your project folder and run:

```powershell
cd F:\flash_bot

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Flash USDT Bot"

# Add your GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/flash-usdt-bot.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Note:** Make sure `.env` is in `.gitignore` - never commit your tokens!

### 3. Deploy to Railway

1. **Sign up/Login to Railway:**
   - Go to https://railway.app
   - Click "Login with GitHub"
   - Authorize Railway

2. **Create New Project:**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose your "flash-usdt-bot" repository

3. **Configure Environment Variables:**
   - Click on your deployed service
   - Go to "Variables" tab
   - Add these variables:
     ```
     TELEGRAM_BOT_TOKEN=8562698045:AAGd0MpCiDoBeQ5wF7EPCf_YdvSsUIDxxWQ
     ADMIN_CHAT_ID=974257946
     ```

4. **Deploy:**
   - Railway will automatically detect Python
   - It will install dependencies from requirements.txt
   - Bot will start automatically using Procfile

5. **Check Logs:**
   - Click "Deployments" tab
   - Click on the latest deployment
   - View logs to ensure bot started successfully
   - Look for: "Bot started successfully!"

### 4. Verify Bot is Running

1. Open Telegram
2. Send `/start` to your bot
3. You should receive the welcome message
4. Test the reply system

## Managing Your Bot

### View Logs
```
Railway Dashboard → Your Project → Deployments → View Logs
```

### Restart Bot
```
Railway Dashboard → Your Project → Settings → Restart
```

### Update Bot
Just push changes to GitHub:
```powershell
git add .
git commit -m "Update bot features"
git push
```
Railway will auto-deploy!

### Stop Bot
```
Railway Dashboard → Your Project → Settings → Delete Service
```

## Troubleshooting

**Bot not starting?**
- Check Variables tab - ensure tokens are correct
- Check logs for errors
- Verify requirements.txt has all dependencies

**Bot stops after a while?**
- Check Railway credits (free tier: $5/month)
- View logs for error messages

**Can't find bot on Telegram?**
- Verify TELEGRAM_BOT_TOKEN is correct
- Check bot isn't stopped in @BotFather

## Railway Free Tier
- $5 free credits per month
- Enough for 24/7 bot operation
- Add credit card for additional credits (no charge unless exceeded)

## Cost Estimate
- Small bot like this: ~$2-3/month
- Free tier covers it completely!

## Support
If you encounter issues:
1. Check Railway logs
2. Verify environment variables
3. Test bot locally first
4. Check Railway status page

---

✅ Your bot is now live 24/7 on Railway!
