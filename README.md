# QuickClaim – AI Powered Income Protection for Delivery Workers

## 📌 Problem Statement
Delivery workers (Swiggy, Zomato, Amazon) lose income due to external disruptions like heavy rain, extreme heat, or pollution. Currently, they have no financial protection against such uncontrollable events.

## 💡 Our Solution
QuickClaim is an AI-powered parametric insurance platform that provides automatic income protection to delivery workers. It detects environmental disruptions and instantly triggers payouts without requiring manual claims.

---

## 👤 Target Persona
- Swiggy/Zomato delivery partners
- Location: Urban areas (e.g., Chennai)
- Income type: Daily/weekly earnings

---

## ⚙️ Workflow of Application
1. User registers on the platform
2. User subscribes to a weekly insurance plan
3. System continuously monitors environmental conditions
4. If disruption occurs (e.g., heavy rain)
5. Claim is automatically triggered
6. Instant payout is credited to the user

---

## 💰 Weekly Premium Model
- Premium: ₹50 per week
- Coverage: Up to ₹500 per disruption
- Pricing is dynamic based on risk level

Example:
- High-risk (rain-prone area): ₹70/week
- Low-risk area: ₹40/week

---

## 🌦️ Parametric Triggers
The system uses predefined conditions to trigger claims automatically:

- Rainfall > 60% → Claim triggered
- Temperature > 40°C → Claim triggered
- AQI > 300 → Claim triggered

No manual claim request is needed.

---

## 🤖 AI/ML Integration
AI is used in:

1. Risk Assessment
   - Predicts probability of disruptions
   - Adjusts weekly premium dynamically

2. Fraud Detection
   - Detects unusual claim patterns
   - Prevents duplicate claims
   - Validates user location

---

## 🔐 Fraud Detection Logic
- One claim per disruption event
- Location verification
- Duplicate claim prevention
- Suspicious activity detection

---

## 🛠️ Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: (Planned) PHP / Node.js
- Database: MySQL
- APIs: Weather API (or mock data)
- Payment: Razorpay (test mode)

---

## 📊 Platform Type Justification
We chose a Web Application because:
- Easy access for all users
- No installation required
- Faster development

---

## 🚀 Future Enhancements
- Real-time API integration
- Mobile application
- Advanced AI models
- Live GPS tracking

---

## 📌 Conclusion
QuickClaim provides a simple, automated, and effective insurance solution for gig workers, ensuring financial stability during unexpected disruptions.
