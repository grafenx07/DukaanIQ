# DukaanIQ - Design Document

## Executive Summary

This document outlines the technical architecture, AI methodology, and implementation strategy for DukaanIQ MVP - an AI-powered inventory management solution for Indian kirana stores.

**Design Philosophy:** Simple, modular, explainable, and scalable.

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   Web App (React/Next.js)                            │  │
│  │   - Dashboard  - Data Entry  - Recommendations       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕ REST API
┌─────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   Backend API (FastAPI/Node.js)                      │  │
│  │   - Auth  - CRUD  - Business Logic                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                        AI LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │   Demand     │  │   Stockout   │  │    Reorder      │  │
│  │  Forecaster  │  │  Predictor   │  │   Calculator    │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
│         ↕                  ↕                    ↕           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │        Festival/Seasonal Adjustment Layer            │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                       DATA LAYER                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   PostgreSQL / SQLite                                │  │
│  │   - Users  - Products  - Sales  - Predictions        │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Principles

1. **Separation of Concerns:** Clear boundaries between presentation, business logic, and AI
2. **Modular AI:** Each AI component is independent and replaceable
3. **API-First:** All functionality exposed via REST APIs
4. **Stateless Backend:** Enables horizontal scaling
5. **Explainable AI:** Every prediction includes reasoning

---

## 2. Technology Stack

### 2.1 Frontend
**Framework:** React with Next.js
**Why:**
- Server-side rendering for fast initial load
- Great mobile responsiveness
- Large ecosystem

**UI Library:** Tailwind CSS + shadcn/ui
**Charts:** Recharts / Chart.js
**State Management:** React Context API (sufficient for MVP)

### 2.2 Backend
**Framework:** FastAPI (Python)
**Why:**
- Native Python integration with AI models
- Fast development
- Automatic API documentation
- Async support

**Alternative:** Node.js + Express (if team prefers JavaScript)

### 2.3 AI/ML Stack
**Primary Library:** Prophet (Facebook)
**Why:**
- Handles seasonality automatically
- Works well with limited data
- Robust to missing data
- Explainable predictions

**Alternatives/Supplements:**
- statsmodels (ARIMA) for comparison
- scikit-learn for classification tasks
- Simple LSTM (if time permits)

**Python Version:** 3.10+
**Key Libraries:**
- pandas (data manipulation)
- numpy (numerical operations)
- prophet (forecasting)
- scikit-learn (utilities)

### 2.4 Database
**MVP:** PostgreSQL
**Why:**
- Reliable and proven
- Good JSON support for flexible schemas
- Easy to host (AWS RDS, Supabase)

**Alternative:** SQLite (for ultra-minimal MVP)

### 2.5 Hosting & Infrastructure
**Frontend:** Vercel / Netlify
**Backend:** AWS EC2 / Railway / Render
**Database:** AWS RDS / Supabase
**AI Processing:** Same server as backend (MVP scale)

---

## 3. Data Model

### 3.1 Database Schema

```sql
-- Users Table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    mobile_number VARCHAR(15) UNIQUE NOT NULL,
    store_name VARCHAR(100) NOT NULL,
    location VARCHAR(200),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

-- Products Table
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    sku_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    unit_price DECIMAL(10, 2),
    current_stock INTEGER DEFAULT 0,
    lead_time_days INTEGER DEFAULT 2,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sales History Table
CREATE TABLE sales_history (
    id SERIAL PRIMARY KEY,
    product_id INTEGER REFERENCES products(id),
    sale_date DATE NOT NULL,
    units_sold INTEGER NOT NULL,
    stock_at_eod INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_id, sale_date)
);

-- Predictions Table
CREATE TABLE predictions (
    id SERIAL PRIMARY KEY,
    product_id INTEGER REFERENCES products(id),
    prediction_date DATE NOT NULL,
    predicted_demand DECIMAL(10, 2),
    confidence_lower DECIMAL(10, 2),
    confidence_upper DECIMAL(10, 2),
    stockout_probability DECIMAL(5, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Recommendations Table
CREATE TABLE recommendations (
    id SERIAL PRIMARY KEY,
    product_id INTEGER REFERENCES products(id),
    recommendation_date DATE NOT NULL,
    action VARCHAR(20), -- 'ORDER', 'WAIT', 'AVOID'
    quantity INTEGER,
    urgency VARCHAR(20), -- 'HIGH', 'MEDIUM', 'LOW'
    reason TEXT,
    accepted BOOLEAN,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Festival Calendar Table
CREATE TABLE festival_calendar (
    id SERIAL PRIMARY KEY,
    festival_name VARCHAR(100),
    festival_date DATE,
    demand_multiplier DECIMAL(3, 2) DEFAULT 1.5,
    affected_categories TEXT[] -- Array of categories
);
```

### 3.2 Data Relationships

```
users (1) ──→ (N) products
products (1) ──→ (N) sales_history
products (1) ──→ (N) predictions
products (1) ──→ (N) recommendations
```

---

## 4. AI/ML Architecture

### 4.1 AI Pipeline Overview

```
Input Data → Preprocessing → Forecasting → Risk Assessment → Recommendations
```

### 4.2 Module 1: Demand Forecasting

**Objective:** Predict next 7 days demand per SKU

**Algorithm:** Prophet (Primary)

**Input Features:**
- Historical daily sales (minimum 14 days)
- Day of week
- Festival flags
- Weekend flags

**Prophet Configuration:**
```python
model = Prophet(
    seasonality_mode='multiplicative',
    daily_seasonality=False,
    weekly_seasonality=True,
    yearly_seasonality=False,  # Not enough data in MVP
    changepoint_prior_scale=0.05
)

# Add custom seasonality
model.add_seasonality(
    name='weekend',
    period=7,
    fourier_order=3
)
```

**Output:**
- `yhat`: Predicted demand
- `yhat_lower`: Lower confidence bound (80%)
- `yhat_upper`: Upper confidence bound (80%)

**Fallback Logic:**
If insufficient data (< 14 days):
- Use simple moving average (7-day)
- Apply category-based defaults

### 4.3 Module 2: Festival/Seasonal Adjustment

**Objective:** Boost predictions during festivals

**Logic:**
```python
def adjust_for_festival(base_prediction, date, category):
    festival = get_festival(date, window=7)  # 7-day window

    if festival:
        multiplier = get_multiplier(festival, category)
        # Examples:
        # Diwali + Snacks = 2.5x
        # Eid + Dairy = 2.0x
        # Weekend + Beverages = 1.3x

        return base_prediction * multiplier

    return base_prediction
```

**Festival Multipliers (Hardcoded for MVP):**

| Festival | Dairy | Snacks | Beverages | Staples |
|----------|-------|--------|-----------|---------|
| Diwali   | 1.8x  | 2.5x   | 2.0x      | 1.5x    |
| Eid      | 2.0x  | 1.8x   | 1.5x      | 2.0x    |
| Holi     | 1.5x  | 2.0x   | 2.5x      | 1.3x    |
| Weekend  | 1.2x  | 1.3x   | 1.4x      | 1.1x    |

### 4.4 Module 3: Stockout Risk Prediction

**Objective:** Calculate probability of stockout in next 7 days

**Algorithm:** Rule-based with probabilistic elements

```python
def calculate_stockout_risk(current_stock, predicted_demand_7d, std_dev):
    """
    Returns: probability (0-100%)
    """
    expected_consumption = sum(predicted_demand_7d)

    # Simple case
    if current_stock < expected_consumption:
        days_until_stockout = current_stock / (expected_consumption / 7)

        if days_until_stockout < 2:
            return 90  # HIGH risk
        elif days_until_stockout < 4:
            return 60  # MEDIUM risk
        else:
            return 30  # LOW risk

    # Account for demand variability
    safety_stock = 1.5 * std_dev  # 1.5 sigma

    if current_stock < (expected_consumption + safety_stock):
        return 40  # MEDIUM-LOW risk

    return 10  # LOW risk
```

### 4.5 Module 4: Reorder Quantity Calculator

**Objective:** Calculate optimal reorder quantity

**Algorithm:** Hybrid (Rule-based + ML-informed)

```python
def calculate_reorder_quantity(
    current_stock,
    predicted_demand_7d,
    lead_time_days,
    safety_factor=1.2
):
    """
    Economic Order Quantity (EOQ) simplified for MVP
    """
    # Demand during lead time
    avg_daily_demand = sum(predicted_demand_7d) / 7
    lead_time_demand = avg_daily_demand * lead_time_days

    # Safety stock (20% buffer)
    safety_stock = avg_daily_demand * lead_time_days * (safety_factor - 1)

    # Reorder point
    reorder_point = lead_time_demand + safety_stock

    # Order quantity (7 days worth)
    order_quantity = avg_daily_demand * 7

    # Decision logic
    if current_stock <= reorder_point:
        return max(0, order_quantity - current_stock)
    else:
        return 0  # No order needed
```

### 4.6 Module 5: Recommendation Engine

**Objective:** Generate human-readable recommendations

**Logic:**
```python
def generate_recommendation(product, prediction, stockout_risk, reorder_qty):
    """
    Returns: {action, quantity, urgency, reason}
    """

    # HIGH URGENCY
    if stockout_risk > 70:
        return {
            'action': 'ORDER',
            'quantity': reorder_qty,
            'urgency': 'HIGH',
            'reason': f'High stockout risk ({stockout_risk}%). Order today.'
        }

    # MEDIUM URGENCY
    elif stockout_risk > 40:
        return {
            'action': 'ORDER',
            'quantity': reorder_qty,
            'urgency': 'MEDIUM',
            'reason': f'Moderate risk. Order within 2 days.'
        }

    # OVERSTOCK
    elif current_stock > 15 * avg_daily_demand:
        return {
            'action': 'AVOID',
            'quantity': 0,
            'urgency': 'LOW',
            'reason': f'Overstock. {days_of_stock} days remaining.'
        }

    # NO ACTION
    else:
        return {
            'action': 'WAIT',
            'quantity': 0,
            'urgency': 'LOW',
            'reason': 'Stock levels healthy.'
        }
```

---

## 5. API Design

### 5.1 Authentication Endpoints

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/verify-otp
POST /api/auth/logout
```

### 5.2 Product Management Endpoints

```
GET    /api/products              # List all products
POST   /api/products              # Add new product
GET    /api/products/{id}         # Get product details
PUT    /api/products/{id}         # Update product
DELETE /api/products/{id}         # Delete product
POST   /api/products/bulk-upload  # CSV upload
```

### 5.3 Sales Data Endpoints

```
POST   /api/sales                 # Add sales entry
GET    /api/sales?date=YYYY-MM-DD # Get sales for date
POST   /api/sales/bulk-upload     # CSV upload
```

### 5.4 AI/Prediction Endpoints

```
POST   /api/predictions/generate  # Trigger prediction for all SKUs
GET    /api/predictions/{product_id}  # Get predictions for product
GET    /api/recommendations        # Get today's recommendations
PUT    /api/recommendations/{id}/accept  # Mark recommendation as accepted
```

### 5.5 Dashboard Endpoints

```
GET    /api/dashboard/summary     # Key metrics
GET    /api/dashboard/risks       # Stockout/overstock risks
GET    /api/dashboard/trends      # Sales trends
```

### 5.6 Example API Response

```json
{
  "recommendations": [
    {
      "product_id": 123,
      "product_name": "Amul Milk 1L",
      "action": "ORDER",
      "quantity": 18,
      "urgency": "HIGH",
      "reason": "High stockout risk (85%). Likely to run out in 2 days.",
      "current_stock": 8,
      "predicted_demand_7d": [6, 7, 6, 8, 7, 6, 9],
      "stockout_probability": 85
    },
    {
      "product_id": 124,
      "product_name": "Parle-G Biscuits",
      "action": "WAIT",
      "quantity": 0,
      "urgency": "LOW",
      "reason": "Stock levels healthy. 8 days remaining.",
      "current_stock": 64,
      "predicted_demand_7d": [8, 9, 7, 8, 10, 8, 9]
    }
  ]
}
```

---

## 6. User Interface Design

### 6.1 Screen Flow

```
Login → Onboarding → Dashboard → [Data Entry | Recommendations | Products]
```

### 6.2 Key Screens

**1. Dashboard (Home)**
- Summary cards: Total SKUs, Stockout Risks, Overstock Items, Cash Locked
- Quick action: "Enter Today's Sales"
- Risk alerts (red/yellow/green indicators)
- Top 5 urgent recommendations

**2. Recommendations Screen**
- Filterable list (All | Order | Wait | Avoid)
- Each item shows:
  - Product name
  - Action badge (color-coded)
  - Quantity
  - Reason (expandable)
  - Accept/Reject buttons

**3. Data Entry Screen**
- Simple form: Product dropdown, Units Sold, Current Stock
- Quick entry mode (pre-filled with yesterday's data)
- CSV upload option

**4. Products Screen**
- List of all SKUs
- Add/Edit/Delete
- Stock level indicators

**5. Analytics Screen (Optional)**
- Sales trends chart
- Forecast accuracy
- Category-wise performance

### 6.3 Design Principles

- **Mobile-First:** 90% of users will access via smartphone
- **Minimal Text:** Use icons, colors, and numbers
- **3-Tap Rule:** Any action within 3 taps
- **Offline-Friendly:** Cache last recommendations
- **Hindi Support:** Toggle between English/Hindi

### 6.4 Color Coding

- 🔴 Red: High urgency / Stockout risk
- 🟡 Yellow: Medium urgency / Caution
- 🟢 Green: Healthy / No action needed
- 🔵 Blue: Overstock / Slow mover

---

## 7. AI Model Training & Deployment

### 7.1 Training Pipeline

```python
# Pseudocode for training pipeline

def train_model_for_product(product_id):
    # 1. Fetch historical data
    sales_data = fetch_sales_history(product_id, days=60)

    # 2. Preprocess
    df = preprocess_data(sales_data)

    # 3. Train Prophet model
    model = Prophet()
    model.fit(df)

    # 4. Generate predictions
    future = model.make_future_dataframe(periods=7)
    forecast = model.predict(future)

    # 5. Apply festival adjustments
    forecast = adjust_for_festivals(forecast, product.category)

    # 6. Save predictions to database
    save_predictions(product_id, forecast)

    # 7. Calculate recommendations
    recommendations = generate_recommendations(product_id, forecast)
    save_recommendations(product_id, recommendations)

    return forecast
```

### 7.2 Training Schedule

- **Initial Training:** When product has 14+ days of data
- **Retraining:** Daily at 2 AM IST (off-peak)
- **On-Demand:** When user manually triggers

### 7.3 Model Versioning

- Store model metadata (training date, accuracy, parameters)
- Keep last 3 model versions per product
- Rollback capability if accuracy drops

### 7.4 Performance Monitoring

**Metrics to Track:**
- MAPE (Mean Absolute Percentage Error)
- Forecast bias (over-prediction vs under-prediction)
- Recommendation acceptance rate
- Stockout incidents (actual vs predicted)

**Alerting:**
- If MAPE > 40% for any product, flag for review
- If acceptance rate < 30%, investigate UX issues

---

## 8. Scalability Considerations

### 8.1 Current MVP Scale
- 100 users
- 50 SKUs per user = 5,000 total SKUs
- Daily predictions: 5,000 × 7 = 35,000 predictions
- Processing time: ~5 seconds per SKU = 7 hours total

**Optimization:** Parallel processing, batch predictions

### 8.2 Future Scale (1 Year)
- 10,000 users
- 500,000 total SKUs
- Require distributed processing (Celery + Redis)
- Consider model caching and incremental updates

### 8.3 Database Optimization
- Index on `product_id`, `sale_date`, `prediction_date`
- Partition `sales_history` by month
- Archive old predictions (> 90 days)

---

## 9. Security Design

### 9.1 Authentication
- OTP-based login (no passwords)
- JWT tokens (15-minute expiry, refresh tokens)
- Rate limiting on OTP requests (max 3 per hour)

### 9.2 Authorization
- Row-level security: Users can only access their own data
- API key for mobile app (if native app built later)

### 9.3 Data Protection
- HTTPS only
- Encrypted database connections
- No PII storage (only mobile number)
- GDPR-compliant data deletion

---

## 10. Testing Strategy

### 10.1 Unit Tests
- AI module tests (prediction accuracy on synthetic data)
- API endpoint tests
- Database query tests

### 10.2 Integration Tests
- End-to-end user flows
- API + AI pipeline integration
- Database transactions

### 10.3 AI Model Validation
- Backtesting on historical data
- Cross-validation (time-series split)
- A/B testing (rule-based vs ML predictions)

### 10.4 User Acceptance Testing
- Beta test with 5-10 real kirana stores
- Collect feedback on recommendations
- Measure actual stockout reduction

---

## 11. Deployment Strategy

### 11.1 MVP Deployment

**Phase 1: Development (Weeks 1-6)**
- Local development environment
- SQLite database
- Manual testing

**Phase 2: Staging (Week 7)**
- Deploy to staging server
- PostgreSQL database
- Beta user testing

**Phase 3: Production (Week 8)**
- Deploy to production
- Monitoring setup
- Gradual rollout (10 users → 50 users → 100 users)

### 11.2 CI/CD Pipeline

```
Git Push → GitHub Actions → Run Tests → Build Docker Image → Deploy to Server
```

### 11.3 Monitoring

**Tools:**
- Application: Sentry (error tracking)
- Infrastructure: AWS CloudWatch / Render metrics
- AI Performance: Custom dashboard (MAPE, prediction counts)

**Alerts:**
- API response time > 5 seconds
- Error rate > 1%
- AI prediction failures

---

## 12. Risk Mitigation

| Risk | Mitigation Strategy |
|------|---------------------|
| Inaccurate predictions with limited data | Use hybrid approach (rules + ML), set clear expectations, show confidence intervals |
| Users don't enter data regularly | Gamification (streak counter), WhatsApp reminders, show value immediately |
| AI model fails | Graceful degradation to rule-based recommendations, show last valid predictions |
| Scalability issues | Modular architecture, async processing, caching layer |
| User trust issues | Explainable recommendations, show accuracy metrics, allow manual overrides |

---

## 13. Success Criteria

### 13.1 Technical Success
✅ API response time < 2 seconds
✅ Prediction accuracy (MAPE) < 25%
✅ 99% uptime during business hours
✅ Zero data loss incidents

### 13.2 User Success
✅ 70%+ recommendation acceptance rate
✅ 80%+ daily active usage (data entry)
✅ 4+ star average rating
✅ 40% reduction in stockouts (user-reported)

### 13.3 Business Success
✅ 100 active users by Week 12
✅ 30% month-over-month growth
✅ Positive unit economics (if monetized)

---

## 14. Future Enhancements

### 14.1 Phase 2 Features
- WhatsApp bot integration for data entry
- Voice input (Hindi/English)
- Supplier integration (automated ordering)
- Multi-store support for small chains

### 14.2 Advanced AI Features
- Demand sensing from external signals (weather, events)
- Price optimization recommendations
- Customer segmentation and personalization
- Anomaly detection (theft, spoilage)

### 14.3 Hardware Integration
- Barcode scanner integration
- Smart weighing scales
- IoT sensors for real-time stock tracking

---

## Appendix A: Technology Alternatives

### A.1 Frontend Alternatives
- **Vue.js + Nuxt:** Lighter than React, easier learning curve
- **Flutter Web:** If planning mobile app later
- **Svelte:** Fastest performance, smaller bundle size

### A.2 Backend Alternatives
- **Django:** If team prefers batteries-included framework
- **Go:** For maximum performance (overkill for MVP)

### A.3 AI Alternatives
- **ARIMA:** More traditional, requires stationarity
- **LSTM:** Better for complex patterns, needs more data
- **XGBoost:** For classification tasks (stockout yes/no)

---

## Appendix B: Code Structure

```
dukaaniq/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py
│   │   │   ├── products.py
│   │   │   ├── sales.py
│   │   │   └── predictions.py
│   │   ├── models/
│   │   ├── services/
│   │   └── main.py
│   ├── ai/
│   │   ├── forecaster.py
│   │   ├── recommender.py
│   │   └── utils.py
│   ├── tests/
│   └── requirements.txt
├── database/
│   └── schema.sql
├── docs/
│   ├── requirements.md
│   └── design.md
└── README.md
```

---

**Document Version:** 1.0
**Last Updated:** February 12, 2026
**Owner:** DukaanIQ Team
**Review Status:** Ready for Implementation
