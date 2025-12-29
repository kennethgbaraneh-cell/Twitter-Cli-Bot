# X CLI BOT 🤖

A powerful command-line interface for managing Twitter bot operations.

## ✨ Features

- 📝 Post tweets from terminal
- 🔍 Fetch user tweets
- 👀 Monitor users for new tweets
- 💬 Reply to tweets
- ❤️ Like tweets
- 📥 View your mentions
- 🎯 Simple menu-driven interface

## 🚀 Quick Start

### 1. Clone Repository
\`\`\`bash
git clone https://github.com/YOUR_USERNAME/twitter-bot-cli.git
cd twitter-cli-bot
\`\`\`

### 2. Install Dependencies
\`\`\`bash
pip install -r requirements.txt
\`\`\`

### 3. Setup API Keys
\`\`\`bash
# Copy template
cp config_template.py config.py

# Edit config.py and add your Twitter API credentials
nano config.py  # or use any text editor
\`\`\`

### 4. Run the Bot
\`\`\`bash
python bot.py
\`\`\`

## 🔑 Getting Twitter API Credentials

1. Go to https://developer.twitter.com/en/portal/dashboard
2. Create a new app
3. Generate API keys and tokens
4. Copy them to `config.py`

## 📖 Usage Examples

### Post a Tweet
\`\`\`
1. Choose option 1
2. Enter your tweet text
3. Hit Enter
\`\`\`

### Monitor a User
\`\`\`
1. Choose option 3
2. Enter username (e.g., elonmusk)
3. Set check interval (seconds)
4. Press Ctrl+C to stop
\`\`\`

### Get User Tweets
\`\`\`
1. Choose option 2
2. Enter username
3. Specify number of tweets (1-100)
\`\`\`

## 🛠️ Requirements

- Python 3.7+
- Tweepy library
- Twitter Developer Account

## 📝 License

MIT License - Use freely!

## 🤝 Contributing

Pull requests welcome!

---

Built with ❤️ for automation enthusiasts