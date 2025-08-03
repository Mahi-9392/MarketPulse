# MarketPulse 📈

A full-stack mock stock trading platform that allows users to practice trading with virtual currency in a risk-free environment. Built with React, Node.js, and real-time WebSocket connections.

![MarketPulse Demo](demo_gifs/MockStocksHomePage.gif)

## ✨ Features

- **Real-time Stock Quotes**: Live price updates powered by WebSocket connections
- **Virtual Trading**: Start with $100k in imaginary currency to practice trading strategies
- **Industry Titans**: Trade stocks from major companies across different sectors
- **Portfolio Management**: Track your investments and view performance insights
- **Interactive Dashboard**: Monitor your portfolio performance with real-time charts and analytics
- **Transaction History**: Complete audit trail of all your buy/sell activities
- **Responsive Design**: Modern UI with dark/light theme support
- **User Authentication**: Secure registration and login system
- **Real-time Notifications**: Get instant updates on price changes and transactions

## 🛠️ Tech Stack

### Frontend
- **React 17** with Redux for state management
- **Tailwind CSS** for modern, responsive styling
- **Chart.js** for data visualization
- **Socket.io-client** for real-time updates
- **React Router** for navigation
- **JWT** for authentication
- **Cypress** for end-to-end testing

### Backend
- **Node.js** with Express.js framework
- **Socket.io** for real-time communication
- **MongoDB** with Mongoose for data persistence
- **JWT authentication** with bcrypt for security
- **RESTful API** architecture
- **WebSocket** for live market data

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Mahi-9392/MarketPulse.git
   cd MarketPulse
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the backend directory:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   PORT=5000
   ```

5. **Start the backend server**
   ```bash
   cd backend
   npm start
   ```

6. **Start the frontend development server**
   ```bash
   cd frontend
   npm start
   ```

7. **Open your browser**
   
   Navigate to `http://localhost:3000` to access the application.

## 📊 Key Components

### Frontend Structure
```
frontend/src/
├── components/
│   ├── Auth/           # Authentication components
│   ├── Dashboard/      # Portfolio dashboard
│   ├── Markets/        # Stock browsing interface
│   ├── Home/           # Landing page components
│   └── Navigation/     # Navigation components
├── actions/            # Redux actions
├── reducers/           # Redux reducers
├── contexts/           # React contexts
└── api/               # API integration
```

### Backend Structure
```
backend/
├── controllers/        # Request handlers
├── models/            # MongoDB schemas
├── routes/            # API routes
├── middleware/        # Authentication middleware
└── web_sockets/      # Real-time functionality
```

## 🎯 Features in Detail

### Real-time Trading
- Live stock price updates every few seconds
- Instant buy/sell transaction processing
- Real-time portfolio value calculations

### Portfolio Management
- Track all purchased stocks
- View individual stock performance
- Monitor overall portfolio growth
- Transaction history with timestamps

### User Experience
- Intuitive, modern interface
- Dark/light theme toggle
- Responsive design for all devices
- Smooth animations and transitions

## 🔧 API Endpoints

### Authentication
- `POST /api/users/signup` - User registration
- `POST /api/users/signin` - User login

### Stocks
- `GET /api/stocks` - Get all available stocks
- `GET /api/stocks/:id` - Get specific stock details

### Transactions
- `POST /api/transactions` - Create new transaction
- `GET /api/transactions` - Get user transactions

### Portfolio
- `GET /api/purchased` - Get user's purchased stocks
- `POST /api/purchased` - Add stock to portfolio

## 🧪 Testing

### Frontend Testing
```bash
cd frontend
npm test
```

### E2E Testing with Cypress
```bash
cd frontend
npm run cypress:open
```

## 📱 Demo

Check out the live demo gifs in the `demo_gifs/` folder:
- [Homepage Demo](demo_gifs/MockStocksHomePage.gif)
- [Stock Browsing](demo_gifs/MockStocksBrowsing.gif)
- [Buying Stocks](demo_gifs/MockStocksBuying.gif)
- [Settings](demo_gifs/MockStocksSettings.gif)

## 🏗️ Architecture

The application follows a modern full-stack architecture:

- **Frontend**: React SPA with Redux state management
- **Backend**: RESTful API with WebSocket support
- **Database**: MongoDB for data persistence
- **Real-time**: Socket.io for live updates
- **Authentication**: JWT-based secure authentication

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

**Important**: This is a mock trading platform for educational purposes only. All stock prices are randomly generated and do not reflect real-world market performance. This application is designed for learning stock market fundamentals and testing trading strategies without financial risk.

## 🙏 Acknowledgments

- Built with React, Node.js, and MongoDB
- Real-time updates powered by Socket.io
- Styled with Tailwind CSS
- Charts powered by Chart.js

---

**MarketPulse** - Your gateway to learning stock trading in a safe, virtual environment! 📈
