# 🦉 OwlMind - AI Study Assistant

Transform your documents into smart study materials with AI-powered summaries, flashcards, and quizzes.

## ✨ Features

- 📄 **Smart Upload** - PDF & text file processing
- 🤖 **AI Summaries** - Free Hugging Face API (no key needed!)
- 🃏 **Flashcards** - Auto-generated from your content
- 🧠 **Quizzes** - Interactive knowledge testing
- 💾 **History** - Save and revisit your summaries

## 🚀 Quick Start

```bash
# Install dependencies
npm run install-all

# Start development
npm run dev
```

**Access:** http://localhost:3001

## ⚙️ Setup

Create these files:

**`server/.env`**
```env
PORT=5001
MONGODB_URI=mongodb://localhost:27017/owlmind
```

**`client/.env.local`**
```env
NEXT_PUBLIC_API_URL=http://localhost:5001/api
```

## 🛠️ Tech Stack

- **Frontend:** Next.js + TailwindCSS
- **Backend:** Node.js + Express + MongoDB
- **AI:** Hugging Face (100% free!)

## 📁 Project Structure

```
owlmind/
├── server/     # API & services
├── client/     # React frontend
└── package.json
```

## 🎯 Usage

1. Upload PDF/TXT file
2. Get AI summary instantly
3. Generate flashcards & quizzes
4. Study smarter!

## 🔧 Troubleshooting

Having issues? Check `TROUBLESHOOTING.md` or run:
```bash
npm run test-setup
```

## 📝 License

MIT - Free for educational use!