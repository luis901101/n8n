# n8n Docker Setup for Binance DCA (Dollar Cost Averaging)

A containerized n8n workflow automation platform configured to execute Dollar Cost Averaging strategies on Binance cryptocurrency exchange with Telegram notifications.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [API Keys Setup](#api-keys-setup)
- [Quick Start](#quick-start)
- [Troubleshooting](#troubleshooting)

## 🎯 Overview

This project provides a Docker Compose setup for running n8n workflows that automate Dollar Cost Averaging (DCA) trading strategies on Binance with Telegram notifications.

## ✅ Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
- Binance account with API access
- Telegram account for notifications
- Basic understanding of cryptocurrency trading

## ⚙️ Configuration

### Environment Variables

Copy the example environment file:

```bash
cp compose/.env.example compose/.env
```

Edit `compose/.env` with your configuration:

```env
# Binance API Configuration
BINANCE_API_KEY=your_binance_api_key
BINANCE_SECRET_KEY=your_binance_secret_key
BINANCE_API_BASE_URL=https://api.binance.com

# Telegram Configuration
TELEGRAM_CHAT_ID=your_chat_id
TELEGRAM_BOT_TOKEN=your_bot_token

# n8n Configuration
N8N_ENCRYPTION_KEY=your_encryption_key
```

For testing, you can use the Binance Testnet:
```env
BINANCE_API_BASE_URL=https://testnet.binance.vision
```

## 🔐 API Keys Setup

### Binance API Keys

1. **Login to Binance**
   - Go to [binance.com](https://www.binance.com)
   - Login to your account

2. **Create API Key**
   - Navigate to Account → API Management
   - Click "Create API"
   - Choose "System generated" API key
   - Complete security verification (2FA, email, etc.)

3. **Configure Permissions**
   - ✅ **Enable Reading** - Required for account info and market data
   - ✅ **Enable Spot & Margin Trading** - Required for DCA orders
   - ❌ **Enable Futures** - Not needed for spot DCA (disable for security)
   - ❌ **Enable Withdrawals** - Not recommended for trading bots

4. **Add IP Restrictions** (Recommended)
   - Add your server's IP address
   - For dynamic IP, consider using a VPS with static IP

5. **Copy Keys**
   - `BINANCE_API_KEY`: Your API Key
   - `BINANCE_SECRET_KEY`: Your Secret Key (keep this secure!)

### Binance Testnet (For Testing)

1. **Access Testnet**
   - Go to [testnet.binance.vision](https://testnet.binance.vision)
   - Login with your GitHub account

2. **Generate Test API Keys**
   - Click "Generate HMAC_SHA256 Key"
   - Copy the API Key and Secret Key
   - Use `BINANCE_API_BASE_URL=https://testnet.binance.vision`

3. **Get Test Funds**
   - Use the testnet faucet to get test USDT/BTC for testing

### Telegram Bot Setup

1. **Create Telegram Bot**
   - Open Telegram and search for @BotFather
   - Send `/newbot` command
   - Follow instructions to create your bot
   - Copy the bot token: `TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz`

2. **Get Your Chat ID**
   - Send a message to your bot
   - Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
   - Find your `chat_id` in the response: `TELEGRAM_CHAT_ID=123456789`

   Or use this method:
   - Search for @userinfobot in Telegram
   - Send `/start` command
   - Copy your user ID as `TELEGRAM_CHAT_ID`

### n8n Encryption Key

Generate a secure encryption key:

```bash
# Generate random 32-character key
openssl rand -hex 32
# or
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Use the output as your `N8N_ENCRYPTION_KEY`.

## 🚀 Quick Start

1. **Setup Environment**
   ```bash
   cd /Users/krrigan/docker/n8n
   cp compose/.env.example compose/.env
   # Edit compose/.env with your API keys
   ```

2. **Start Services**
   ```bash
   docker compose -p n8n up -d --force-recreate
   ```
   or simply
   ```
   ./run-docker-compose
   ```

3. **Access n8n**
   - Open your browser to the configured URL
   - Login with your n8n credentials

## 🔧 Troubleshooting

### Common Issues

#### Binance API Errors

| Error Code | Description | Solution |
|------------|-------------|----------|
| -1021 | Timestamp outside recvWindow | Check server time synchronization |
| -2010 | NEW_ORDER_REJECTED | Verify account balance and trading permissions |
| -1003 | Too many requests | Implement rate limiting in workflows |
| -2015 | Invalid API key | Check API key is correct and active |

#### Telegram Issues

- **Bot not responding**: Ensure bot token is correct and bot is started
- **Messages not received**: Verify chat ID and that you've sent `/start` to the bot
- **403 Forbidden**: Bot may be blocked or chat ID incorrect

#### Environment Variables

- **Keys not loading**: Ensure `.env` file is in the correct location (`compose/.env`)
- **Special characters**: Wrap values in quotes if they contain special characters

### Security Best Practices

- **Never commit** `.env` file to version control
- **Use IP restrictions** on Binance API keys
- **Regular key rotation** - periodically regenerate API keys
- **Minimal permissions** - only enable required API permissions
- **Monitor usage** - regularly check API key usage in Binance

## ⚠️ Disclaimer

**Trading cryptocurrencies involves substantial risk of loss. This software is provided for educational purposes only.**

- Understand the risks involved in cryptocurrency trading
- Never invest more than you can afford to lose  
- Test thoroughly with small amounts or testnet before using real funds
- Consider consulting with a financial advisor

---

For support, please check the logs and verify your configuration matches this documentation.
