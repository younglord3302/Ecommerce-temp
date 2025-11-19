# 🛍️ MERN E-Commerce Application

A full-stack e-commerce application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) featuring user authentication, product management, shopping cart functionality, and a responsive design.

![MERN Stack](https://img.shields.io/badge/MERN-Stack-green) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white) ![React.js](https://img.shields.io/badge/React.js-61DAFB?style=flat&logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Database Models](#database-models)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### User Management
- 🔐 User registration and login
- 📧 Email-based authentication
- 🔒 JWT token-based authorization
- 👤 User profile management
- 🛡️ Protected routes

### Product Management
- 📦 Product catalog display
- 🔍 Product search and filtering
- 📱 Responsive product cards
- 📄 Detailed product pages
- 📸 Image support (ready for Cloudinary)

### Shopping Cart
- 🛒 Add/remove items
- 📊 Quantity adjustment
- 💰 Dynamic price calculation
- 🍪 Local storage persistence
- 📋 Order summary

### Admin Features (API Ready)
- 👨‍💼 Admin user roles
- 📝 Product CRUD operations
- 🛒 Order management
- 📊 User administration

### Security & Performance
- 🛡️ Helmet.js security headers
- 🚦 Rate limiting
- 🔐 Input validation and sanitization
- ⚡ Optimized React performance
- 🎯 Bootstrap responsive design

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: Helmet, CORS, bcryptjs
- **Validation**: Express-validator

### Frontend
- **Library**: React.js 18+
- **State Management**: Redux Toolkit
- **Routing**: React Router v6
- **UI Framework**: React Bootstrap
- **HTTP Client**: Axios
- **Styling**: Bootstrap 5 + Custom CSS

### Development Tools
- **Version Control**: Git
- **API Testing**: Postman/Thunder Client
- **Deployment**: Ready for Heroku/Vercel

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v16 or higher)
- **MongoDB** (Local installation or MongoDB Atlas)
- **Git** (for version control)
- **npm** or **yarn** (package managers)

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/mern-ecommerce-app.git
cd mern-ecommerce-app
```

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd ../frontend
```

2. Install dependencies:
```bash
npm install
```

## 🔧 Environment Setup

### Backend Environment (.env)

Create a `.env` file in the `backend` directory:

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_super_secret_jwt_key_here
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### MongoDB Setup

#### Option 1: Local MongoDB
1. Install MongoDB Community Server
2. Start MongoDB service: `mongod`
3. Update `MONGODB_URI` in `.env` as above

#### Option 2: MongoDB Atlas (Cloud)
1. Create account at [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a cluster and database
3. Get connection string and update `MONGODB_URI`

## 🎯 Running the Application

### Development Mode

#### Start Backend Server
```bash
cd backend
npm run dev
```
Server will run on: `http://localhost:5000`

#### Start Frontend Application
```bash
cd frontend
npm start
```
Frontend will run on: `http://localhost:3000`

### Production Mode

#### Backend Build
```bash
cd backend
npm start
```

#### Frontend Build
```bash
cd frontend
npm run build
```

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/profile` | Get user profile (Protected) |

### Product Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get single product |
| POST | `/api/products` | Create product (Admin) |
| PUT | `/api/products/:id` | Update product (Admin) |
| DELETE | `/api/products/:id` | Delete product (Admin) |

### Order Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders` | Create new order (Protected) |
| GET | `/api/orders/:id` | Get order by ID (Protected) |

### User Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/profile` | Get user profile |
| PUT | `/api/users/profile` | Update user profile |

## 📂 Project Structure

```
ecommerce-app/
├── backend/
│   ├── controllers/        # Route controllers
│   │   ├── authController.js
│   │   ├── productController.js
│   │   └── orderController.js
│   ├── middleware/         # Custom middleware
│   │   ├── auth.js
│   │   └── errorHandler.js
│   ├── models/            # Mongoose models
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── Order.js
│   ├── routes/            # API routes
│   │   ├── auth.js
│   │   ├── products.js
│   │   ├── orders.js
│   │   └── users.js
│   ├── utils/             # Utility functions
│   │   └── generateToken.js
│   ├── config/            # Database config
│   ├── server.js          # Express app entry
│   ├── .env               # Environment variables
│   └── package.json
├── frontend/
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   │   ├── Header.js
│   │   │   ├── Footer.js
│   │   │   └── Product.js
│   │   ├── pages/         # Page components
│   │   │   ├── HomePage.js
│   │   │   ├── ProductPage.js
│   │   │   ├── CartPage.js
│   │   │   ├── LoginPage.js
│   │   │   ├── RegisterPage.js
│   │   │   └── ProfilePage.js
│   │   ├── store/         # Redux store
│   │   │   ├── store.js
│   │   │   └── slices/
│   │   │       └── cartSlice.js
│   │   ├── App.js         # Main app component
│   │   └── App.css        # Global styles
│   └── package.json
├── .gitignore             # Git ignore rules
└── README.md             # Project documentation
```

## 🗄️ Database Models

### User Model
```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (required, hashed),
  role: String (enum: ['user', 'admin'], default: 'user'),
  avatar: String,
  shippingAddress: {
    address: String,
    city: String,
    postalCode: String,
    country: String
  },
  timestamps: true
}
```

### Product Model
```javascript
{
  user: ObjectId (ref: 'User'),
  name: String (required),
  image: String (required),
  brand: String (required),
  category: String (required),
  description: String (required),
  reviews: [Review Schema],
  rating: Number (default: 0),
  numReviews: Number (default: 0),
  price: Number (required, default: 0),
  countInStock: Number (required, default: 0),
  timestamps: true
}
```

### Order Model
```javascript
{
  user: ObjectId (ref: 'User'),
  orderItems: [{
    name: String,
    quantity: Number,
    image: String,
    price: Number,
    product: ObjectId (ref: 'Product')
  }],
  shippingAddress: {
    address: String,
    city: String,
    postalCode: String,
    country: String
  },
  paymentMethod: String,
  paymentResult: Object,
  itemsPrice: Number,
  taxPrice: Number,
  shippingPrice: Number,
  totalPrice: Number,
  isPaid: Boolean (default: false),
  paidAt: Date,
  isDelivered: Boolean (default: false),
  deliveredAt: Date,
  timestamps: true
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -am 'Add feature'`
4. Push to the branch: `git push origin feature-name`
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Traversy Media](https://www.traversymedia.com/) - MERN stack tutorials
- [React Bootstrap](https://react-bootstrap.github.io/) - UI components
- [Redux Toolkit](https://redux-toolkit.js.org/) - State management

## 📞 Support

If you have any questions or need help, feel free to open an issue on GitHub.

---

**Happy Shopping! 🛍️**
