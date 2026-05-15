# Razorpay Payment Integration Guide for SkillSwap

## Overview
Razorpay is the **easiest and most popular payment gateway in India**. This guide provides step-by-step instructions to integrate Razorpay for premium subscriptions in SkillSwap.

---

## Step 1: Create Razorpay Account

### 1.1 Sign Up
1. Visit [https://razorpay.com](https://razorpay.com)
2. Click **"Sign Up"** button
3. Choose **"I'm a Merchant"**
4. Fill in:
   - Business Name: `SkillSwap`
   - Email: Your email
   - Phone: Your phone number
5. Verify email and complete KYC (Know Your Customer)

### 1.2 Get API Keys
1. Log in to [Razorpay Dashboard](https://dashboard.razorpay.com)
2. Go to **Settings → API Keys**
3. Copy your:
   - **Key ID** (public key for frontend)
   - **Key Secret** (private key for backend) ⚠️ Keep this SECRET!

---

## Step 2: Backend Setup (Node.js/Express)

### 2.1 Install Dependencies
```bash
cd server
npm install razorpay crypto
```

### 2.2 Environment Variables
Add to `server/.env`:
```env
RAZORPAY_KEY_ID=your_key_id_here
RAZORPAY_KEY_SECRET=your_key_secret_here
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret_here
```

### 2.3 Create Payment Controller
Create `server/controllers/paymentController.js`:

```javascript
const Razorpay = require('razorpay');
const crypto = require('crypto');
const User = require('../models/User');

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID,
  key_secret: process.env.RAZORPAY_KEY_SECRET,
});

// Create order for premium subscription
exports.createOrder = async (req, res) => {
  try {
    const { amount, planType } = req.body; // amount in paise (e.g., 2000 for ₹20)
    const userId = req.user._id;

    const options = {
      amount, // Amount in paise
      currency: 'INR',
      receipt: `order_${userId}_${Date.now()}`,
      payment_capture: 1, // Auto-capture payment
      notes: {
        userId,
        planType,
        email: req.user.email,
      },
    };

    const order = await razorpay.orders.create(options);

    // Save order reference in DB (optional, for tracking)
    await User.findByIdAndUpdate(userId, {
      $push: {
        orders: {
          razorpayOrderId: order.id,
          amount,
          status: 'pending',
          createdAt: new Date(),
        },
      },
    });

    res.json({
      orderId: order.id,
      amount: order.amount,
      currency: order.currency,
      keyId: process.env.RAZORPAY_KEY_ID,
    });
  } catch (error) {
    console.error('Order creation failed:', error);
    res.status(500).json({ message: 'Failed to create order' });
  }
};

// Verify payment and update user
exports.verifyPayment = async (req, res) => {
  try {
    const { 
      razorpay_order_id, 
      razorpay_payment_id, 
      razorpay_signature 
    } = req.body;

    const userId = req.user._id;

    // Verify signature
    const body = razorpay_order_id + '|' + razorpay_payment_id;
    const expectedSignature = crypto
      .createHmac('sha256', process.env.RAZORPAY_KEY_SECRET)
      .update(body)
      .digest('hex');

    if (expectedSignature !== razorpay_signature) {
      return res.status(400).json({ 
        verified: false, 
        message: 'Invalid payment signature' 
      });
    }

    // Fetch payment details from Razorpay
    const payment = await razorpay.payments.fetch(razorpay_payment_id);

    if (payment.status === 'captured') {
      // Update user to premium
      const user = await User.findByIdAndUpdate(
        userId,
        {
          isPremium: true,
          premiumExpiresAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000), // 30 days
          lastPaymentId: razorpay_payment_id,
        },
        { new: true }
      );

      return res.json({
        verified: true,
        message: 'Payment successful! You are now premium.',
        user,
      });
    } else {
      return res.status(400).json({
        verified: false,
        message: 'Payment not captured',
      });
    }
  } catch (error) {
    console.error('Payment verification failed:', error);
    res.status(500).json({ message: 'Payment verification failed' });
  }
};

// Webhook handler for payment events
exports.webhook = async (req, res) => {
  try {
    const signature = req.headers['x-razorpay-signature'];
    const body = JSON.stringify(req.body);

    const expectedSignature = crypto
      .createHmac('sha256', process.env.RAZORPAY_WEBHOOK_SECRET)
      .update(body)
      .digest('hex');

    if (signature !== expectedSignature) {
      return res.status(400).json({ message: 'Invalid webhook signature' });
    }

    const { event, payload } = req.body;

    if (event === 'payment.captured') {
      const { id, notes } = payload.payment;
      const userId = notes.userId;

      // Update user to premium
      await User.findByIdAndUpdate(userId, {
        isPremium: true,
        premiumExpiresAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
        lastPaymentId: id,
      });

      console.log(`✅ Payment captured for user: ${userId}`);
    }

    if (event === 'payment.failed') {
      console.log(`❌ Payment failed: ${payload.payment.id}`);
    }

    res.json({ received: true });
  } catch (error) {
    console.error('Webhook processing error:', error);
    res.status(500).json({ message: 'Webhook processing failed' });
  }
};
```

### 2.4 Create Payment Routes
Create `server/routes/paymentRoutes.js`:

```javascript
const express = require('express');
const { 
  createOrder, 
  verifyPayment, 
  webhook 
} = require('../controllers/paymentController');
const { protect } = require('../middleware/authMiddleware');

const router = express.Router();

// Protected routes (require authentication)
router.post('/create-order', protect, createOrder);
router.post('/verify-payment', protect, verifyPayment);

// Webhook route (public, but verified via signature)
router.post('/webhook', webhook);

module.exports = router;
```

### 2.5 Register Routes in Server
In `server/server.js`, add:

```javascript
const paymentRoutes = require('./routes/paymentRoutes');

// ... other routes ...

app.use('/api/payments', paymentRoutes);
```

### 2.6 Update User Model (Optional but Recommended)
In `server/models/User.js`, add fields:

```javascript
// Add to User schema
isPremium: { type: Boolean, default: false },
premiumExpiresAt: { type: Date },
lastPaymentId: { type: String },

// Track orders for accounting
orders: [{
  razorpayOrderId: String,
  razorpayPaymentId: String,
  amount: Number,
  status: String, // 'pending', 'captured', 'failed'
  createdAt: { type: Date, default: Date.now },
}],
```

---

## Step 3: Frontend Setup (React)

### 3.1 Install Dependencies
```bash
cd client
npm install razorpay-checkout-button
# or use Razorpay directly from CDN in HTML
```

### 3.2 Create Payment Service
Update `client/src/services/apiService.js`:

```javascript
// Add payment endpoints
export const paymentAPI = {
  createOrder: async (amount, planType) => {
    const response = await api.post('/payments/create-order', {
      amount,
      planType,
    });
    return response;
  },

  verifyPayment: async (razorpayOrderId, razorpayPaymentId, razorpaySignature) => {
    const response = await api.post('/payments/verify-payment', {
      razorpay_order_id: razorpayOrderId,
      razorpay_payment_id: razorpayPaymentId,
      razorpay_signature: razorpaySignature,
    });
    return response;
  },
};
```

### 3.3 Create Premium Payment Component
Create `client/src/components/payment/PremiumCheckout.jsx`:

```javascript
import { useState } from 'react';
import { motion } from 'framer-motion';
import { Crown, Lock } from 'lucide-react';
import { paymentAPI } from '../../services/apiService';
import toast from 'react-hot-toast';

export default function PremiumCheckout() {
  const [loading, setLoading] = useState(false);

  const handlePayment = async () => {
    setLoading(true);
    try {
      // Step 1: Create order on backend
      const orderResponse = await paymentAPI.createOrder(2000, 'monthly'); // ₹20 = 2000 paise

      const { orderId, keyId } = orderResponse.data;

      // Step 2: Open Razorpay checkout
      const options = {
        key: keyId,
        amount: 2000, // in paise
        currency: 'INR',
        name: 'SkillSwap',
        description: 'Premium Monthly Subscription',
        order_id: orderId,
        handler: async (response) => {
          try {
            // Step 3: Verify payment on backend
            const verifyResponse = await paymentAPI.verifyPayment(
              response.razorpay_order_id,
              response.razorpay_payment_id,
              response.razorpay_signature
            );

            if (verifyResponse.data.verified) {
              toast.success('🎉 Welcome to Premium! You now have unlimited access.');
              // Refresh user data or redirect
              window.location.href = '/profile';
            }
          } catch (error) {
            toast.error('Payment verification failed');
            console.error(error);
          }
        },
        prefill: {
          name: 'User Name', // Get from auth store
          email: 'user@example.com', // Get from auth store
          contact: '9999999999', // Get from auth store
        },
        theme: {
          color: '#0671B5', // Razorpay blue (or SkillSwap cyan: #06b6d4)
        },
        modal: {
          ondismiss: () => {
            setLoading(false);
            toast.error('Payment cancelled');
          },
        },
      };

      const rzp = new window.Razorpay(options);
      rzp.open();
    } catch (error) {
      toast.error(error.response?.data?.message || 'Failed to create order');
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <motion.div
      initial={{ opacity: 0, scale: 0.95 }}
      animate={{ opacity: 1, scale: 1 }}
      className="bg-gradient-to-br from-amber-400 to-orange-500 rounded-3xl p-8 text-white text-center space-y-4"
    >
      <Crown className="h-12 w-12 mx-auto" />
      <h3 className="text-2xl font-bold">Upgrade to Premium</h3>
      <p className="text-sm opacity-90">Unlock unlimited sessions, priority support, and exclusive features</p>

      <div className="bg-white/20 rounded-2xl p-4 my-6">
        <p className="text-4xl font-bold">₹20<span className="text-sm">/month</span></p>
        <p className="text-xs opacity-75">2-week free trial included</p>
      </div>

      <ul className="text-left space-y-2 text-sm">
        <li className="flex items-center gap-2">
          <checkmark className="h-4 w-4" /> Unlimited sessions
        </li>
        <li className="flex items-center gap-2">
          <checkmark className="h-4 w-4" /> Priority mentor matching
        </li>
        <li className="flex items-center gap-2">
          <checkmark className="h-4 w-4" /> Advanced AI Tutor
        </li>
      </ul>

      <button
        onClick={handlePayment}
        disabled={loading}
        className="w-full bg-white text-orange-600 font-bold py-3 rounded-2xl hover:bg-orange-50 disabled:opacity-50 transition-all mt-6"
      >
        {loading ? 'Processing...' : 'Upgrade Now'}
      </button>

      <p className="text-xs opacity-75">
        <Lock className="h-3 w-3 inline mr-1" />
        Secure payment powered by Razorpay
      </p>
    </motion.div>
  );
}
```

### 3.4 Add Razorpay Script to HTML
In `client/index.html`, add before closing `</body>`:

```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

### 3.5 Update Profile Page
Replace the "Upgrade to Premium" button in `client/src/pages/Profile.jsx`:

```javascript
import PremiumCheckout from '../components/payment/PremiumCheckout';

// In the Profile component render:
{!user?.isPremium && <PremiumCheckout />}
{user?.isPremium && (
  <div className="text-center text-green-600 font-semibold">
    ✅ You have premium access until {new Date(user.premiumExpiresAt).toLocaleDateString()}
  </div>
)}
```

---

## Step 4: Testing

### 4.1 Test Credentials
Razorpay provides **test mode** credentials in dashboard:

**Test Cards:**
- **Success:** `4111 1111 1111 1111`
- **Failure:** `4222 2222 2222 2222`
- Any future expiry date
- Any 3-digit CVV

### 4.2 Testing Process
1. Log in with a test account
2. Click "Upgrade to Premium"
3. Use test card: `4111 1111 1111 1111`
4. Enter any future expiry and CVV
5. OTP: `000000`

### 4.3 Check in Dashboard
- Go to [Razorpay Dashboard](https://dashboard.razorpay.com)
- Navigate to **Payments** or **Orders**
- Verify test payments appear

---

## Step 5: Go Live

### 5.1 Activate Live Keys
1. Go to **Settings → API Keys**
2. Switch from **Test Mode** to **Live Mode**
3. Copy **Live Key ID** and **Live Secret**

### 5.2 Update Environment
Swap test keys in `server/.env` with live keys:
```env
RAZORPAY_KEY_ID=live_key_here
RAZORPAY_KEY_SECRET=live_secret_here
```

### 5.3 Redeploy Backend & Frontend
```bash
# Deploy to production server
npm run build
```

---

## Step 6: Security Best Practices

### 6.1 Protect API Keys
✅ **DO:**
- Store keys in `.env` file (not in code)
- Use `process.env` in backend
- Never share secret key

❌ **DON'T:**
- Commit `.env` to git
- Log API keys
- Expose secret in frontend response

### 6.2 Webhooks (Optional but Recommended)
Use webhooks for payment events:

1. Go to **Settings → Webhooks**
2. Add endpoint: `https://yourdomain.com/api/payments/webhook`
3. Select events: `payment.captured`, `payment.failed`
4. Copy webhook secret to `.env`

### 6.3 Verify Signature
Always verify Razorpay signatures to prevent fraud:
```javascript
// Already implemented in paymentController.js above
```

---

## Step 7: Troubleshooting

| Issue | Solution |
|-------|----------|
| **Order creation fails** | Check RAZORPAY_KEY_ID in .env; verify backend is running |
| **Payment not captured** | Check RAZORPAY_KEY_SECRET; verify Razorpay dashboard settings |
| **User not marked premium** | Verify verifyPayment signature check; check database connection |
| **Razorpay popup doesn't open** | Ensure script loaded: `<script src="...checkout.js"></script>` |
| **Test mode errors** | Use correct test card; ensure dashboard is in Test Mode |

---

## Step 8: Monitor & Analytics

### In Razorpay Dashboard:
- **Payments**: View all transactions
- **Reports**: Generate transaction reports
- **Settlements**: Check payouts to bank
- **Notifications**: Set up SMS/email alerts

---

## Cost & Fee Structure
- **Setup Fee:** Free
- **Transaction Fee:** 2% + ₹3 per transaction (can negotiate for high volume)
- **Settlement:** Daily, T+1 (next business day)
- **Supports:** Credit Cards, Debit Cards, UPI, Wallets, BNPL

---

## Helpful Links
- 📚 [Razorpay API Documentation](https://razorpay.com/docs/api)
- 🎓 [Razorpay Tutorials](https://youtu.be/QcRHD3Gao3E)
- 💬 [Community Support](https://razorpay.com/support)
- 🐛 [Report Issues](https://github.com/razorpay/razorpay-node)

---

## Next Steps
1. ✅ Set up Razorpay account and get API keys
2. ✅ Implement backend payment controller and routes
3. ✅ Build frontend checkout component
4. ✅ Test with test mode credentials
5. ✅ Go live with production keys
6. ✅ Monitor transactions in dashboard

**Estimated Time:** 2-3 hours for complete integration

---

**Questions?** Visit [Razorpay Support](https://razorpay.com/support) or check the SkillSwap documentation.
