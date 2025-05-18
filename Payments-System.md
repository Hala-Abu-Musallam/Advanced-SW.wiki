
**The Payments System handles all financial transactions within the HopeConnect platform, including donations, sponsorship payments, and emergency contributions. It ensures secure, trackable, and transparent processing of every payment made by donors or sponsors.**
**This module is tightly integrated with the donation, orphan, and campaign systems.**


**# Key Features**
## **One-time and recurring donations**
## **Payments for orphan sponsorships**
## **Emergency donations handling**
## **Secure payment processing via Stripe (or placeholder logic)**
## **Donation history per user**
## **Linking payments to specific orphans, campaigns, or causes**
## **Admin analytics for donation monitoring**


## **# Folder Structure**
## controllers/paymentController.js
## models/payment.js
## routes/paymentRoutes.js
## middlewares/authMiddleware.js

# Create-intent
POST /api/payments/create-intent
Body:
`{`
  `"amount": 100,`
  `"currency": "USD",`
  `"payment_method": "pm_card_visa"`
`}`

# Get Payments
GET /api/payments 

# getpaymentstate
GET /api/payments/stats

# **Security & Validation**
## JWT-based authentication required for donors
## Input validation using middleware
## Stripe API keys stored securely in environment variables (.env)
## All payment attempts (including failed ones) are logged


**# Future Enhancements**
## Stripe recurring billing integration
## Refund system
## Admin refund approval flow
## Monthly donation reports
## Auto-reminders for failed payments

