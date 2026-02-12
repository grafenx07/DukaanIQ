# SmartStock Bharat - Requirements Document

## Executive Summary

**Project Name:** SmartStock Bharat
**Target Users:** Small kirana store owners in India
**Core Problem:** Stockouts and overstock leading to lost revenue and cash flow issues
**Solution:** AI-driven inventory reorder recommendations using minimal data input

**One-Line Value Proposition:**
SmartStock Bharat predicts short-term demand for kirana stores and tells owners exactly what to reorder and what to avoid, reducing stockouts and dead inventory.

---

## 1. Problem Statement

### 1.1 Current Pain Points
- **Stockouts:** 30-40% of kirana stores face frequent stockouts of fast-moving items, leading to lost sales
- **Overstock:** ₹2,000-₹5,000 locked in slow-moving inventory per store on average
- **Manual Decision Making:** Owners rely on gut feeling rather than data
- **No Digital Tools:** Most kiranas lack POS systems or inventory management software
- **Cash Flow Issues:** Poor inventory decisions impact working capital

### 1.2 Target User Profile
- Small kirana store owners (1-2 employees)
- Managing 50-200 SKUs
- Monthly revenue: ₹50,000 - ₹3,00,000
- Limited technical expertise
- Smartphone access but minimal computer literacy

---

## 2. MVP Scope (8-10 Weeks)

### 2.1 What the MVP WILL Do
✅ Provide AI-driven reorder recommendations for top 20-50 SKUs
✅ Predict 7-day demand per product
✅ Alert on stockout and overstock risks
✅ Account for Indian festivals and seasonal patterns
✅ Simple manual data entry (CSV or web form)
✅ Visual dashboard with actionable insights

### 2.2 What the MVP Will NOT Do
❌ Hardware/IoT integration
❌ Computer vision for shelf monitoring
❌ Supplier/distributor integrations
❌ Multi-store management
❌ Real-time POS integration
❌ Complex supply chain optimization

**Rationale:** Focus on solving ONE problem exceptionally well with minimal dependencies.

---

## 3. Functional Requirements

### 3.1 User Authentication & Onboarding
**FR-1.1:** User registration with mobile number and OTP verification
**FR-1.2:** Single-store profile setup (store name, location, category)
**FR-1.3:** Guided onboarding flow (max 5 minutes)

### 3.2 Product Management
**FR-2.1:** Add/edit/delete SKUs with basic details:
- Product name
- Category (Dairy, Snacks, Beverages, etc.)
- Current stock quantity
- Unit price
- Supplier lead time (default: 2 days)

**FR-2.2:** Support for 20-50 products in MVP
**FR-2.3:** Bulk upload via CSV template

### 3.3 Sales & Inventory Data Entry
**FR-3.1:** Daily sales entry per SKU (manual form or CSV)
**FR-3.2:** Current stock level update
**FR-3.3:** Historical data requirement: Minimum 14 days for AI predictions
**FR-3.4:** Data validation and error handling

**Example Data Format:**
```
Date       | SKU      | Units Sold | Current Stock
2024-02-01 | Milk     | 6          | 20
2024-02-01 | Biscuits | 8          | 40
```

### 3.4 AI Demand Forecasting
**FR-4.1:** Per-SKU demand prediction for next 7 days
**FR-4.2:** Confidence intervals for predictions
**FR-4.3:** Automatic model retraining with new data
**FR-4.4:** Festival/seasonal adjustment layer

**Prediction Output:**
- Expected daily demand
- Stockout probability (%)
- Days until stockout (if applicable)

### 3.5 Smart Reorder Recommendations
**FR-5.1:** Calculate optimal reorder quantity per SKU
**FR-5.2:** Prioritize recommendations by urgency
**FR-5.3:** Provide human-readable explanations

**Example Recommendations:**
- ✅ "Order 18 units of Milk today - likely to run out in 3 days"
- ⚠️ "Order 12 units of Bread tomorrow - moderate stockout risk"
- ❌ "Do NOT reorder Chips - slow mover, 15 days stock remaining"

**FR-5.4:** Reorder logic considers:
- Current stock
- Predicted demand
- Lead time
- Safety stock buffer (20%)
- Budget constraints (optional)

### 3.6 Inventory Risk Dashboard
**FR-6.1:** Visual dashboard showing:
- 🔴 High stockout risk SKUs (< 3 days stock)
- 🟡 Medium risk SKUs (3-5 days stock)
- 🔵 Overstock SKUs (> 15 days stock)
- 💰 Cash locked in slow-moving inventory

**FR-6.2:** Key metrics:
- Total inventory value
- Stockout risk count
- Overstock risk count
- Forecast accuracy (MAPE)

**FR-6.3:** Trend charts:
- Sales trends (7-day, 30-day)
- Stock level trends
- Forecast vs actual comparison

### 3.7 Festival & Seasonal Awareness
**FR-7.1:** Hardcoded festival calendar for MVP:
- Diwali
- Eid
- Holi
- Pongal/Makar Sankranti
- Raksha Bandhan
- Christmas

**FR-7.2:** Weekend demand spike detection
**FR-7.3:** Automatic demand multiplier during festival periods (1.5x - 3x based on category)

---

## 4. Non-Functional Requirements

### 4.1 Performance
**NFR-1.1:** Dashboard load time < 2 seconds
**NFR-1.2:** AI prediction generation < 5 seconds for 50 SKUs
**NFR-1.3:** Support 100 concurrent users (MVP scale)

### 4.2 Usability
**NFR-2.1:** Mobile-responsive design (primary device: smartphone)
**NFR-2.2:** Hindi + English language support
**NFR-2.3:** Maximum 3 clicks to reach any feature
**NFR-2.4:** Minimal text, maximum visual indicators

### 4.3 Reliability
**NFR-3.1:** 99% uptime during business hours (6 AM - 10 PM IST)
**NFR-3.2:** Automatic data backup daily
**NFR-3.3:** Graceful degradation if AI service fails (show last predictions)

### 4.4 Security
**NFR-4.1:** HTTPS encryption for all data transmission
**NFR-4.2:** OTP-based authentication
**NFR-4.3:** Data isolation per store
**NFR-4.4:** No PII storage beyond mobile number

### 4.5 Scalability (Post-MVP)
**NFR-5.1:** Architecture supports multi-store expansion
**NFR-5.2:** Modular AI pipeline for easy model upgrades
**NFR-5.3:** API-first design for future integrations

---

## 5. Success Metrics

### 5.1 Primary Metrics
- **Stockout Reduction:** Target 40% reduction in stockout incidents
- **Overstock Reduction:** Target 30% reduction in excess inventory value
- **Forecast Accuracy:** MAPE (Mean Absolute Percentage Error) < 25%
- **Time Saved:** 2-3 hours per week in inventory decision-making

### 5.2 User Engagement Metrics
- Daily active users (DAU)
- Data entry completion rate
- Recommendation acceptance rate
- User retention (Week 4)

### 5.3 Business Impact Metrics
- Average inventory turnover improvement
- Cash flow improvement (estimated)
- Revenue impact from reduced stockouts

---

## 6. User Stories

### 6.1 Core User Journeys

**US-1: First-Time Setup**
As a kirana owner, I want to quickly set up my store profile and add my top products so I can start getting recommendations within 15 minutes.

**US-2: Daily Sales Entry**
As a kirana owner, I want to enter today's sales in under 5 minutes so I can maintain accurate data without disrupting my work.

**US-3: Morning Reorder Check**
As a kirana owner, I want to check what to reorder each morning so I can place orders before my supplier's cutoff time.

**US-4: Festival Preparation**
As a kirana owner, I want to know how much extra stock to order before Diwali so I don't miss sales or waste money on excess inventory.

**US-5: Slow-Mover Identification**
As a kirana owner, I want to see which products are not selling so I can avoid reordering them and free up cash.

---

## 7. Data Requirements

### 7.1 Input Data
- **Minimum Historical Data:** 14 days of sales data
- **Optimal Historical Data:** 30-60 days for better accuracy
- **Data Frequency:** Daily updates

### 7.2 Data Quality
- Handle missing data (interpolation for gaps < 3 days)
- Outlier detection and handling
- Data validation rules (e.g., sales cannot exceed stock)

### 7.3 External Data (Optional Enhancement)
- Weather data (for beverage demand)
- Local event calendar
- Market price trends

---

## 8. Constraints & Assumptions

### 8.1 Constraints
- MVP budget: Minimal cloud costs (< $100/month)
- Development time: 8-10 weeks
- Team size: 2-4 developers
- No hardware dependencies

### 8.2 Assumptions
- Users have smartphone with internet access
- Users can dedicate 5-10 minutes daily for data entry
- Supplier lead time is relatively consistent (2-3 days)
- Users manage 20-50 core SKUs (not entire inventory)

---

## 9. Future Enhancements (Post-MVP)

### Phase 2 (3-6 months)
- WhatsApp bot for data entry
- POS integration (basic)
- Multi-store support
- Supplier catalog integration

### Phase 3 (6-12 months)
- Computer vision for shelf monitoring
- Automated reordering
- Demand sensing from external signals
- Community insights (aggregated trends)

---

## 10. Risk Analysis

| Risk | Impact | Mitigation |
|------|--------|------------|
| Low user adoption due to data entry friction | High | Simplify entry, provide CSV templates, show value quickly |
| Inaccurate predictions with limited data | Medium | Set clear expectations, hybrid rule-based + ML approach |
| Users don't trust AI recommendations | High | Provide explanations, allow manual overrides, show accuracy metrics |
| Technical complexity delays MVP | Medium | Use proven libraries (Prophet), avoid custom models initially |

---

## 11. Compliance & Ethics

### 11.1 Data Privacy
- Minimal data collection (only business data, no personal data)
- Clear privacy policy
- User data deletion on request

### 11.2 Ethical AI
- Transparent predictions (explainable AI)
- No bias in recommendations
- Human-in-the-loop design (recommendations, not automation)

---

## Appendix A: Glossary

- **SKU:** Stock Keeping Unit (individual product)
- **Stockout:** When a product is completely out of stock
- **Overstock:** Excess inventory beyond reasonable demand
- **Lead Time:** Time between placing an order and receiving stock
- **MAPE:** Mean Absolute Percentage Error (forecast accuracy metric)
- **Safety Stock:** Buffer inventory to prevent stockouts

---

**Document Version:** 1.0
**Last Updated:** February 12, 2026
**Owner:** SmartStock Bharat Team
