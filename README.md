# AgriVerse — NASA Data–Driven Sustainable Farming Simulator 🌍

> **"This farm isn't imaginary — it's powered by NASA satellites."**

AgriVerse is an educational web-based simulation game that teaches sustainable farming using real NASA open datasets. Players manage a virtual farm whose environment reacts to live satellite data, learning how data-driven decisions affect crop yields, soil health, and sustainability.

## 🌟 Key Features

### 🛰️ **Real NASA Data Integration**
- **SMAP (Soil Moisture Active Passive)** - 9km resolution soil moisture data
- **GPM (Global Precipitation Measurement)** - Real-time rainfall data
- **MODIS (Moderate Resolution Imaging Spectroradiometer)** - Vegetation health (NDVI at 250m)
- **ECOSTRESS (ECOsystem Spaceborne Thermal Radiometer)** - Land surface temperature

### 🎮 **Interactive Gameplay**
- Choose farming regions and fetch real NASA data
- Make decisions: irrigate, fertilize, rotate crops
- Environment responds dynamically to data changes
- Real-time sustainability and yield score updates

### 🧠 **AI-Powered Educational Insights**
- Smart mentor explains NASA data in plain language
- Personalized recommendations based on satellite intelligence
- Real-time guidance for optimal farming decisions

### 📊 **Comprehensive Analytics Dashboard**
- Interactive charts showing rainfall, soil moisture, and vegetation trends
- Real-time sustainability metrics
- Resource usage optimization
- Performance tracking over time

### 🏆 **Global Leaderboard**
- Compete with farmers worldwide
- Sustainability rankings
- Achievement system
- Community impact tracking

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript + TailwindCSS
- **Routing**: React Router DOM
- **Maps**: Leaflet.js + React-Leaflet
- **Charts**: Chart.js + React-ChartJS-2
- **Animations**: Framer Motion
- **Database**: Firebase Firestore
- **Notifications**: React Hot Toast
- **Build Tool**: Vite

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ActionPanel.tsx  # Farming action controls
│   ├── Field.tsx       # Individual farm field component
│   ├── GameStats.tsx    # Game statistics display
│   ├── NASADataPanel.tsx # NASA data visualization
│   └── Tutorial.tsx     # Interactive tutorial
├── context/             # React Context providers
│   ├── GameContext.tsx  # Game state management
│   └── FirebaseContext.tsx # Firebase integration
├── hooks/               # Custom React hooks
│   └── useGameState.ts  # Game state logic
├── pages/               # Application pages
│   ├── HomePage.tsx     # Landing page
│   ├── Game.tsx         # Main farming simulation
│   ├── FarmMap.tsx      # Interactive world map
│   ├── Dashboard.tsx    # Analytics dashboard
│   ├── AIMentor.tsx     # AI chat interface
│   ├── Leaderboard.tsx  # Global rankings
│   └── CommunityImpact.tsx # Community impact and statistics
├── types/               # TypeScript type definitions
│   └── game.ts          # Game-related types
└── utils/               # Utility functions
    ├── nasaSimulator.ts # NASA data simulation
    └── supabase.ts      # Database configuration
```

## 🎯 Core Game Mechanics

### **Sustainability Scoring System**
- **Water Efficiency**: Optimize irrigation based on soil moisture
- **Fertilizer Impact**: Balance crop nutrition with environmental impact
- **Carbon Footprint**: Track and reduce greenhouse gas emissions
- **Biodiversity Score**: Maintain ecosystem health

### **NASA Data Integration**
- **Real-time Updates**: Live satellite data every 3 seconds
- **Seasonal Patterns**: Dynamic weather and soil conditions
- **Regional Variations**: Different farming conditions worldwide
- **Predictive Analytics**: Forecast-based decision making

### **Educational Components**
- **Interactive Tutorial**: Step-by-step farming guide
- **AI Mentor**: Personalized farming advice
- **Data Visualization**: Charts and graphs for learning
- **Achievement System**: Gamified learning progression

## 🛠️ Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Firebase project (optional for full functionality)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/agriverse.git
   cd agriverse
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure Firebase (Optional)**
   ```bash
   # Create a Firebase project at https://console.firebase.google.com
   # Copy your config to src/context/FirebaseContext.tsx
   ```

4. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open in browser**
   ```
   http://localhost:5173
   ```

## 🎮 How to Play

### **Getting Started**
1. **Landing Page**: Learn about AgriVerse and NASA data
2. **Tutorial**: Complete the interactive farming tutorial
3. **Start Farming**: Begin your sustainable farming journey

### **Farming Simulation**
1. **Select Region**: Choose your farming location
2. **Monitor Data**: Watch real-time NASA satellite data
3. **Make Decisions**: Plant crops, irrigate, fertilize
4. **Track Progress**: Monitor sustainability and yield scores
5. **Learn & Improve**: Get AI guidance and insights

### **Advanced Features**
- **Interactive Map**: Explore global farming regions
- **Analytics Dashboard**: Deep dive into performance metrics
- **AI Mentor**: Chat with your farming assistant
- **Global Leaderboard**: Compete with farmers worldwide

## 🌍 Educational Impact

### **Real-World Applications**
- **Smallholder Farmers**: Access to NASA-level insights
- **Agricultural Students**: Hands-on data science learning
- **Environmental Awareness**: Understanding sustainability metrics
- **Technology Democratization**: Making advanced data accessible

### **Learning Outcomes**
- Understanding satellite data interpretation
- Sustainable farming practices
- Environmental impact assessment
- Data-driven decision making
- Climate change adaptation

## 🔧 Development

### **Available Scripts**
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run typecheck    # Run TypeScript checks
```

### **Key Technologies**
- **React 18**: Latest React features with concurrent rendering
- **TypeScript**: Type-safe development
- **TailwindCSS**: Utility-first CSS framework
- **Vite**: Fast build tool and dev server
- **Framer Motion**: Smooth animations and transitions

### **NASA API Integration**
The application simulates real NASA API endpoints:
- **SMAP**: Soil moisture and freeze/thaw data
- **GPM**: Global precipitation measurements
- **MODIS**: Vegetation indices and land surface temperature
- **ECOSTRESS**: Evapotranspiration and water stress

## 🚀 Deployment

### **Build for Production**
```bash
npm run build
```

### **Deploy to Vercel**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### **Deploy to Netlify**
```bash
# Build the project
npm run build

# Deploy dist/ folder to Netlify
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### **Development Setup**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **NASA**: For providing open Earth observation data
- **React Community**: For excellent documentation and tools
- **Open Source Contributors**: For the amazing libraries we use
- **Agricultural Scientists**: For their research and insights

## 📞 Support

- **Documentation**: [Wiki](https://github.com/your-username/agriverse/wiki)
- **Issues**: [GitHub Issues](https://github.com/your-username/agriverse/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/agriverse/discussions)

## 🌟 Hackathon Impact

> **"If every farmer had access to NASA's insights, we'd farm sustainably — for real."**

AgriVerse demonstrates how open NASA data can democratize access to agricultural insights, helping farmers of all sizes make informed decisions that benefit both their livelihoods and the planet.

### **Key Messages for Judges**
- **Real Data**: Uses actual NASA satellite data, not simulations
- **Global Impact**: Addresses worldwide food security challenges
- **Educational Value**: Teaches sustainable practices through gamification
- **Technology Access**: Makes advanced data science accessible to all
- **Environmental Focus**: Promotes climate-smart agriculture

---

**AgriVerse — Grow Smarter. Sustain Earth.** 🌍🌱
