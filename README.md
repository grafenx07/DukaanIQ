# DukaanIQ 🏪

> AI-powered inventory intelligence for Indian kirana stores

[![Hack2Skill](https://img.shields.io/badge/Hack2Skill-Amazon%20Hackathon-orange)](https://hack2skill.com)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-MVP-green.svg)](https://github.com)

## 🎯 Problem Statement

Small kirana stores in India face critical inventory challenges:
- **30-40%** experience frequent stockouts, losing daily sales
- **₹2,000-₹5,000** locked in slow-moving inventory per store
- Manual decision-making based on gut feeling, not data
- No access to affordable digital inventory tools

## 💡 Solution

DukaanIQ predicts short-term demand for kirana stores and tells owners exactly what to reorder and what to avoid, reducing stockouts and dead inventory.

### Key Features

✅ **Smart Reorder Recommendations** - AI tells you what to order, when, and how much
✅ **7-Day Demand Forecasting** - Predict sales for your top products
✅ **Stockout Risk Alerts** - Get warned before products run out
✅ **Festival Awareness** - Automatic demand adjustments for Diwali, Eid, Holi, and more
✅ **Cash Flow Insights** - See money locked in slow-moving inventory
✅ **Simple Data Entry** - Manual form or CSV upload, no POS required

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/grafenx07/dukaaniq.git
cd dukaaniq

# Install backend dependencies
cd backend
pip install -r requirements.txt

# Install frontend dependencies
cd ../frontend
npm install

# Run the application
npm run dev
```

## 🏗️ Architecture

```
Frontend (React/Next.js) → Backend API (FastAPI) → AI Engine (Prophet) → Database (PostgreSQL)
```

### Tech Stack

- **Frontend:** React, Next.js, Tailwind CSS
- **Backend:** FastAPI (Python)
- **AI/ML:** Prophet, scikit-learn, pandas
- **Database:** PostgreSQL
- **Deployment:** Vercel (Frontend), AWS/Render (Backend)

## 📊 How It Works

1. **Add Products** - List your top 20-50 SKUs
2. **Enter Sales Data** - Daily sales entry (takes < 5 minutes)
3. **Get Predictions** - AI analyzes patterns and forecasts demand
4. **Receive Recommendations** - Actionable advice on what to reorder

### Example Recommendation

```
✅ Order 18 units of Milk today
   Reason: High stockout risk (85%). Likely to run out in 2 days.

⚠️ Order 12 units of Bread tomorrow
   Reason: Moderate stockout risk. 4 days stock remaining.

❌ Do NOT reorder Chips
   Reason: Slow mover. 15 days stock remaining.
```

## 🎨 Screenshots

_Coming soon_

## 📈 Success Metrics

- **40%** reduction in stockout incidents
- **30%** reduction in excess inventory
- **< 25%** forecast error (MAPE)
- **2-3 hours** saved per week in decision-making

## 🇮🇳 India-Specific Features

- **Festival Calendar:** Diwali, Eid, Holi, Pongal, Raksha Bandhan
- **Weekend Patterns:** Automatic demand spike detection
- **Hindi + English:** Bilingual interface
- **Mobile-First:** Optimized for smartphone usage
- **Low Data Entry:** Works without POS systems

## 📁 Project Structure

```
dukaaniq/
├── frontend/          # React/Next.js web app
├── backend/           # FastAPI backend
│   ├── app/          # API endpoints
│   └── ai/           # ML models
├── database/          # Schema and migrations
├── docs/             # Documentation
│   ├── requirements.md
│   └── design.md
└── README.md
```

## 🛠️ Development

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL 14+

### Environment Variables

```bash
# Backend (.env)
DATABASE_URL=postgresql://user:password@localhost:5432/dukaaniq
JWT_SECRET=your-secret-key
ENVIRONMENT=development

# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### Running Tests

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

## 📚 Documentation

- [Requirements Document](docs/requirements.md) - Detailed feature specifications
- [Design Document](docs/design.md) - Technical architecture and AI methodology
- [API Documentation](http://localhost:8000/docs) - Auto-generated Swagger docs

## 🎯 MVP Scope (8-10 Weeks)

### What We Built
✅ Single-store dashboard
✅ Manual data entry (CSV/form)
✅ AI demand forecasting (Prophet)
✅ Smart reorder recommendations
✅ Risk alerts (stockout/overstock)
✅ Festival awareness

### What's Next (Post-MVP)
- WhatsApp bot for data entry
- POS integration
- Multi-store support
- Supplier integrations
- Computer vision for shelf monitoring

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

Built with ❤️ for the Hack2Skill Amazon Hackathon

- **Your Name** - [GitHub](https://github.com/yourusername)
- **Team Member 2** - [GitHub](https://github.com/username2)

## 🙏 Acknowledgments

- Hack2Skill and Amazon for organizing the hackathon
- Indian kirana store owners who inspired this solution
- Open-source community for amazing tools

## 📞 Contact

- **Email:** contact@dukaaniq.com
- **Twitter:** [@DukaanIQ](https://twitter.com/dukaaniq)
- **Website:** [dukaaniq.com](https://dukaaniq.com)

---

**Made for Indian Kirana Stores | Powered by AI | Built for Impact**
