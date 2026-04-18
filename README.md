# Gridcoin Backend

A decentralized energy trading platform with integrated payment gateway. This backend service enables peer-to-peer energy trading, blockchain integration, smart meter management, and secure payment processing.

## 🌟 Features

- **Energy Trading**: Buy and sell energy with real-time listings
- **Blockchain Integration**: Smart contract interactions for transparent transactions
- **Smart Meter Management**: IoT-enabled meter readings and monitoring
- **Payment Processing**: Stripe integration for secure transactions
- **User Authentication**: JWT-based secure authentication
- **Real-time Updates**: WebSocket support via Socket.io
- **Caching**: Redis for performance optimization
- **Invoice Generation**: Automated PDF invoice creation
- **Rate Limiting**: API rate limiting for security
- **Machine Learning**: ML services for energy forecasting

## 🚀 Prerequisites

- **Node.js**: v14.0.0 or higher
- **MongoDB**: v4.0 or higher
- **Redis**: v6.0 or higher
- **Stripe Account**: For payment processing
- **Web3 Provider**: For blockchain integration (e.g., Infura, Alchemy)

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd gridcoin/backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables** (see [Environment Variables](#-environment-variables) section)

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/gridcoin
MONGODB_NAME=gridcoin

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRY=7d

# Blockchain
WEB3_PROVIDER_URL=https://mainnet.infura.io/v3/your-project-id
BLOCKCHAIN_NETWORK=mainnet
SMART_CONTRACT_ADDRESS=0x...

# Stripe
STRIPE_SECRET_KEY=sk_...
STRIPE_PUBLISHABLE_KEY=pk_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email Service
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# Frontend URL
FRONTEND_URL=http://localhost:3000

# ABI Paths
ENERGY_MARKET_ABI_PATH=./abi/EnergyMarket.json
GRID_TOKEN_ABI_PATH=./abi/GridToken.json
```

### Database Setup

MongoDB collections are automatically created through Mongoose schemas. Initial setup:

```bash
npm run dev
```

### Redis Configuration

Redis is used for caching and session management. Ensure Redis is running:

```bash
redis-server
```

## 🏃 Running the Server

### Development Mode

```bash
npm run dev
```

This runs the server with nodemon for auto-restart on file changes.

### Production Mode

```bash
npm start
```

## 📁 Project Structure

```
backend/
├── abi/                      # Smart contract ABIs
│   ├── EnergyMarket.json
│   └── GridToken.json
├── config/                   # Configuration files
│   ├── blockchain.js         # Web3 and blockchain setup
│   ├── db.js                 # MongoDB configuration
│   └── redis.js              # Redis configuration
├── controllers/              # Request handlers
│   ├── auth.controller.js
│   ├── energy.controller.js
│   ├── meter.controller.js
│   ├── payment.controller.js
│   ├── stripe.payment.controller.js
│   └── user.controller.js
├── middleware/               # Express middleware
│   ├── auth.middleware.js    # JWT verification
│   └── error.middleware.js   # Error handling
├── models/                   # MongoDB schemas
│   ├── User.js
│   ├── EnergyListing.js
│   ├── MeterReading.js
│   ├── Payment.js
│   ├── Transaction.js
│   ├── Invoice.js
│   └── Subscription.js
├── routes/                   # API route definitions
│   ├── auth.routes.js
│   ├── energy.routes.js
│   ├── meter.routes.js
│   ├── payment.routes.js
│   ├── user.routes.js
│   └── ml.routes.js
├── services/                 # Business logic
│   ├── blockchain.service.js
│   ├── iot.service.js
│   ├── ml.service.js
│   ├── payment.service.js
│   └── stripe.service.js
├── socket/                   # WebSocket handlers
│   └── socket.js
├── utils/                    # Utility functions
│   ├── helpers.js
│   ├── invoice.generator.js
│   └── payment.utils.js
├── server.js                 # Entry point
├── package.json
└── README.md
```

## 🔌 API Endpoints

### Authentication Routes (`/api/auth`)
- `POST /register` - User registration
- `POST /login` - User login
- `POST /logout` - User logout
- `GET /verify` - Verify JWT token
- `POST /refresh-token` - Refresh JWT token

### User Routes (`/api/users`)
- `GET /profile` - Get user profile
- `PUT /profile` - Update user profile
- `GET /dashboard` - Get user dashboard data
- `DELETE /:id` - Delete user account

### Energy Trading Routes (`/api/energy`)
- `GET /listings` - Get all energy listings
- `POST /listings` - Create energy listing
- `GET /listings/:id` - Get listing details
- `PUT /listings/:id` - Update listing
- `DELETE /listings/:id` - Delete listing
- `POST /listings/:id/purchase` - Purchase energy

### Meter Management Routes (`/api/meters`)
- `POST /readings` - Submit meter reading
- `GET /readings` - Get meter readings
- `GET /readings/:id` - Get reading details
- `POST /calibrate` - Calibrate meter
- `GET /analytics` - Get meter analytics

### Payment Routes (`/api/payments`)
- `POST /create-payment-intent` - Create Stripe payment intent
- `GET /history` - Get payment history
- `GET /:id` - Get payment details
- `POST /refund/:id` - Refund payment
- `POST /webhook/stripe` - Stripe webhook handler

### ML Routes (`/api/ml`)
- `POST /forecast` - Generate energy forecast
- `GET /predictions` - Get prediction history
- `POST /train` - Train ML model

## 🔐 Authentication

The API uses JWT (JSON Web Tokens) for authentication. Include the token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

## 💳 Stripe Payment System

The Gridcoin backend features a **comprehensive Stripe payment integration** for secure, reliable payment processing. This is a core component of the energy trading platform.

### 🎯 Stripe Capabilities

- **One-Time Payments**: Direct payment processing for energy purchases
- **Recurring Subscriptions**: Automated billing for energy subscription plans
- **Refunds & Disputes**: Full refund management and dispute handling
- **Webhooks**: Real-time payment event notifications
- **PCI Compliance**: Secure handling of payment data
- **Multiple Payment Methods**: Cards, digital wallets, bank transfers
- **3D Secure**: Enhanced security for international payments
- **Revenue Recognition**: Detailed transaction reporting

### 🔧 Stripe Setup

#### 1. Create Stripe Account

1. Sign up at [stripe.com](https://stripe.com)
2. Complete identity verification
3. Enable test mode initially
4. Retrieve API keys from Dashboard → Developers → API keys

#### 2. Environment Configuration

Add to your `.env` file:

```env
# Stripe API Keys
STRIPE_SECRET_KEY=sk_live_xxx...          # Live secret key
STRIPE_PUBLISHABLE_KEY=pk_live_xxx...     # Live publishable key
STRIPE_WEBHOOK_SECRET=whsec_xxx...        # Webhook signing secret

# Stripe Settings
STRIPE_API_VERSION=2023-10-16             # API version
STRIPE_CURRENCY=usd                       # Default currency
```

#### 3. Webhook Configuration

1. Go to Stripe Dashboard → Developers → Webhooks
2. Add endpoint: `https://your-domain.com/api/payments/webhook/stripe`
3. Select events:
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`
   - `charge.refunded`
   - `customer.subscription.updated`
   - `invoice.payment_succeeded`

4. Copy webhook signing secret to `.env`

### 📋 Payment Flow

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Client initiates purchase on energy listing             │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Backend creates Payment Intent via Stripe API           │
│    POST /api/payments/create-payment-intent                │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Client completes payment in Stripe checkout/modal       │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Stripe processes payment & sends webhook                │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Backend webhook handler updates order status            │
│    POST /api/payments/webhook/stripe                       │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Transaction recorded in MongoDB                         │
│    Invoice generated via PDFKit                            │
│    Real-time notification via Socket.io                    │
└────────────────┬──────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Client receives payment confirmation                    │
└─────────────────────────────────────────────────────────────┘
```

### 🔌 Payment API Endpoints

#### Create Payment Intent
```http
POST /api/payments/create-payment-intent
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "amount": 50000,              // Amount in cents ($500.00)
  "currency": "usd",
  "description": "Energy purchase",
  "listingId": "507f1f77bcf86cd799439011",
  "metadata": {
    "energyKwh": 100,
    "sellerId": "507f1f77bcf86cd799439012"
  }
}

// Response
{
  "clientSecret": "pi_xxx_secret_xxx",
  "paymentIntentId": "pi_xxx",
  "amount": 50000,
  "status": "requires_payment_method"
}
```

#### Get Payment History
```http
GET /api/payments/history?limit=10&offset=0
Authorization: Bearer <jwt_token>

// Response
{
  "payments": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "paymentIntentId": "pi_xxx",
      "amount": 50000,
      "status": "succeeded",
      "listingId": "507f1f77bcf86cd799439012",
      "timestamp": "2026-04-18T10:30:00Z",
      "invoiceUrl": "https://..."
    }
  ],
  "total": 250000,
  "count": 5
}
```

#### Process Refund
```http
POST /api/payments/refund/507f1f77bcf86cd799439011
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "reason": "customer_request",
  "amount": 25000  // Optional: partial refund in cents
}

// Response
{
  "refundId": "re_xxx",
  "status": "succeeded",
  "amount": 50000,
  "createdAt": "2026-04-18T10:35:00Z"
}
```

#### Stripe Webhook Handler
```http
POST /api/payments/webhook/stripe
Content-Type: application/json
Stripe-Signature: <signature>

// Automatically handles:
// - payment_intent.succeeded
// - payment_intent.payment_failed
// - charge.refunded
// - customer.subscription.updated
```

### 📁 Stripe Integration Files

| File | Purpose |
|------|---------|
| [services/stripe.service.js](services/stripe.service.js) | Core Stripe API interactions |
| [controllers/stripe.payment.controller.js](controllers/stripe.payment.controller.js) | Request handlers for payment endpoints |
| [controllers/payment.controller.js](controllers/payment.controller.js) | General payment logic |
| [routes/payment.routes.js](routes/payment.routes.js) | Payment API route definitions |
| [models/Payment.js](models/Payment.js) | Payment data schema |
| [utils/payment.utils.js](utils/payment.utils.js) | Payment helper functions |

### 💾 Payment Data Model

```javascript
// Payment Schema Structure
{
  _id: ObjectId,
  userId: ObjectId,              // Buyer
  sellerId: ObjectId,            // Seller
  listingId: ObjectId,           // Energy listing
  amount: Number,                // Amount in cents
  currency: String,              // 'usd', 'eur', etc.
  status: String,                // 'pending', 'succeeded', 'failed', 'refunded'
  paymentIntentId: String,       // Stripe payment intent ID
  chargeId: String,              // Stripe charge ID
  stripeCustomerId: String,      // Stripe customer ID
  description: String,
  invoiceNumber: String,
  invoiceUrl: String,            // PDF invoice URL
  refundId: String,              // If refunded
  refundReason: String,
  refundedAmount: Number,
  metadata: {
    energyKwh: Number,
    pricePerKwh: Number,
    deliveryDate: Date
  },
  createdAt: Date,
  updatedAt: Date,
  completedAt: Date
}
```

### 🔒 Security Best Practices

1. **Never Log Sensitive Data**: Stripe keys and tokens are never logged
2. **HTTPS Only**: All payment endpoints require HTTPS in production
3. **Webhook Verification**: All webhook signatures are verified using `stripe.webhooks.constructEvent()`
4. **Rate Limiting**: Payment endpoints have strict rate limiting
5. **PCI Compliance**: Payment data handled according to PCI DSS standards
6. **Environment Isolation**: Test and live keys are separate
7. **Input Validation**: All payment inputs validated with Joi

### ⚠️ Error Handling

Payment errors are caught and handled gracefully:

```javascript
// Common Stripe Errors
- card_error: Decline, authentication failure, or processing error
- rate_limit_error: API rate limit exceeded
- authentication_error: Invalid API key
- api_error: API connection problem
- invalid_request_error: Invalid parameters

// All errors return consistent JSON response
{
  "success": false,
  "error": "Your card was declined",
  "code": "card_declined",
  "paymentIntentId": "pi_xxx"
}
```

### 📊 Payment Monitoring

Monitor payments through:
1. **Stripe Dashboard**: Real-time payment status and analytics
2. **Webhooks**: Automatic event handling via webhook handler
3. **MongoDB**: Query Payment collection for historical data
4. **Logs**: Structured logging of payment events

### 🧪 Testing with Stripe Test Cards

Use these test card numbers in development:

| Scenario | Card Number | Expiry | CVC |
|----------|------------|--------|-----|
| Success | 4242 4242 4242 4242 | Any future date | Any 3 digits |
| Decline | 4000 0000 0000 0002 | Any future date | Any 3 digits |
| Requires Auth | 4000 0025 0000 3155 | Any future date | Any 3 digits |

### 📚 Resources

- [Stripe Documentation](https://stripe.com/docs)
- [Stripe API Reference](https://stripe.com/docs/api)
- [Stripe Node.js SDK](https://github.com/stripe/stripe-node)
- [Stripe Payment Intents Guide](https://stripe.com/docs/payments/payment-intents)

## ⚡ Real-time Features

WebSocket connections are established via Socket.io for:
- Real-time price updates
- Live energy trading notifications
- Payment status updates
- Meter reading alerts

## 🧪 Testing

Run the test suite:

```bash
npm test
```

## 📚 Technologies Used

- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **Redis** - Caching
- **Web3.js** - Blockchain interaction
- **Stripe** - Payment processing
- **Socket.io** - Real-time communication
- **JWT** - Authentication
- **Nodemailer** - Email service
- **PDFKit** - PDF generation

## 🔒 Security Features

- CORS enabled
- Rate limiting on API endpoints
- Helmet for HTTP headers security
- JWT token verification
- Password hashing with bcryptjs
- Input validation with Joi
- Secure environment variable management

## 📝 Error Handling

The application implements centralized error handling through the error middleware. All errors are caught and formatted consistently.

## 🚀 Deployment

### Using Docker (Optional)

Create a `Dockerfile`:

```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

Build and run:

```bash
docker build -t gridcoin-backend .
docker run -p 5000:5000 --env-file .env gridcoin-backend
```

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Commit with clear messages
4. Push to your branch
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For issues, questions, or suggestions, please open an issue on the repository.

## 🔗 Related Repositories

- Frontend: [Gridcoin Frontend](https://github.com/your-org/gridcoin-frontend)
- Smart Contracts: [Gridcoin Contracts](https://github.com/your-org/gridcoin-contracts)

---

**Last Updated**: April 2026
