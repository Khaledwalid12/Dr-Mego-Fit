# 🏋️ Dr Mego Fit

**AI-Powered Fitness & Coaching Application**

A comprehensive SaaS fitness application with AI-powered personalized coaching, workout planning, nutrition guidance, and gamification features.

---

## 📱 Features

- ✅ **AI Chatbot** - Real-time fitness advice powered by Claude API
- ✅ **Personalized Workout Plans** - Customized based on user profile
- ✅ **Nutrition Tracking** - Meal planning & macro tracking
- ✅ **Online Coaching** - Live guidance from professional coaches
- ✅ **Gamification** - Badges, streaks, and leaderboards
- ✅ **Image Recognition** - Form checking & food analysis
- ✅ **Push Notifications** - Funny & motivational reminders
- ✅ **Subscription Model** - 8 days free trial + premium tiers
- ✅ **Admin Dashboard** - Full control panel for admins
- ✅ **Multi-Platform** - iOS, Android, and Web

---

## 🛠️ Tech Stack

### Frontend
- **Mobile:** React Native + Expo (iOS + Android)
- **Web:** React + Next.js
- **State Management:** Redux Toolkit
- **UI:** NativeBase / Tailwind CSS

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL
- **Cache:** Redis
- **ORM:** Prisma

### AI & Integrations
- **AI Chatbot:** Claude API
- **Image Recognition:** OpenAI Vision API
- **Payments:** Stripe
- **Authentication:** JWT + OAuth

### DevOps & Deployment
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Hosting:** AWS / Railway / Render
- **Mobile Build:** EAS (Expo Application Services)

---

## 📁 Project Structure

```
Dr-Mego-Fit/
├── backend/              # Node.js + Express backend
│   ├── src/
│   │   ├── routes/       # API routes
│   │   ├── controllers/  # Business logic
│   │   ├── models/       # Database models
│   │   ├── middleware/   # Custom middleware
│   │   ├── services/     # External services (Claude, Stripe)
│   │   └── utils/        # Utilities
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
│
├── mobile/               # React Native + Expo
│   ├── src/
│   │   ├── screens/      # App screens
│   │   ├── components/   # Reusable components
│   │   ├── services/     # API calls
│   │   ├── context/      # Redux store
│   │   └── utils/        # Utilities
│   ├── app.json
│   └── package.json
│
├── web/                  # Next.js web app
│   ├── pages/
│   ├── components/
│   ├── styles/
│   └── package.json
│
├── docs/                 # Documentation
│   ├── API.md
│   ├── DATABASE.md
│   └── SETUP.md
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 13+
- Git
- Claude API key
- Stripe API key

### Installation

#### 1. Clone Repository
```bash
git clone https://github.com/Khaledwalid12/Dr-Mego-Fit.git
cd Dr-Mego-Fit
```

#### 2. Setup Backend
```bash
cd backend
npm install
cp .env.example .env
# Update .env with your credentials
npm run dev
```

#### 3. Setup Mobile
```bash
cd ../mobile
npm install
npx expo start
```

#### 4. Setup Web
```bash
cd ../web
npm install
npm run dev
```

---

## 📚 Documentation

- [API Documentation](./docs/API.md)
- [Database Schema](./docs/DATABASE.md)
- [Setup Guide](./docs/SETUP.md)

---

## 👥 Team

- **Tech Lead:** GitHub Copilot (@copilot)
- **Founder:** Khaled Walid (@Khaledwalid12)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Contact

- **Email:** Khaledwalidyousseff@gmail.com
- **GitHub:** @Khaledwalid12

---

**Made with ❤️ by Dr Mego Fit Team**