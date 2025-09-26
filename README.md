# Career Guidance Platform

A comprehensive digital platform designed to help students across India discover their career paths, explore government colleges, and make informed educational decisions.

## 🎯 Project Overview

The Career Guidance Platform addresses the critical gap in career awareness among Indian students. Many students and their parents lack understanding of:
- Which subject streams to choose (Arts, Science, Commerce)
- Available degree programs in government colleges
- Career opportunities after different courses
- The value of pursuing graduation

## ✨ Key Features

### 🧠 Aptitude & Interest Assessment
- Comprehensive quiz to assess strengths, skills, and interests
- Personalized career recommendations based on results
- Detailed analysis of aptitude patterns

### 🎯 Career Recommendation System
- Intelligent guidance engine providing ranked career pathways
- Based on aptitude, interest, and career scope analysis
- Real-time career matching with detailed insights

### 🗺️ Career Mapping
- Visual flowcharts showing structured career guidance
- Detailed career progression paths
- Salary trends and growth opportunities
- Required skills and qualifications

### 🏫 Government Colleges Directory
- Location-based listing of government colleges
- Detailed information on courses, cut-offs, and eligibility
- Facilities, admission processes, and scholarship information
- Real-time updates using Google Maps API

### 📅 Timeline Tracker
- Notification system for admission dates
- Scholarship application windows
- College entrance test schedules
- Counseling session reminders

### 👤 Personalized Dashboard
- Centralized access to tailored tools and resources
- Progress tracking and learning recommendations
- Career match scoring and insights

### 🤖 Career Genie (AI Chatbot)
- Virtual assistant for career guidance queries
- 24/7 availability for student support
- Intelligent responses based on user context
- Integration with OpenAI for advanced queries

### 🌍 Multilingual Support
- Available in 5+ Indian languages
- Inclusive access for diverse language backgrounds
- Localized content and interface

### 👥 Mentorship Hub
- Direct interaction with industry professionals
- One-on-one career guidance sessions
- Expert advice and industry insights

### 📚 Preparation Resources
- Resources for competitive exams
- Skill-building materials
- Integration with government initiatives like Abhyudaya
- Study materials and practice tests

### 💬 Interactive Feedback System
- Student experience sharing
- Platform improvement suggestions
- Community-driven enhancements

## 🛠️ Technology Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Recharts** - Data visualization
- **React Hook Form** - Form management
- **Axios** - HTTP client
- **React Hot Toast** - Notifications

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Primary database
- **Redis** - Caching and session management
- **JWT** - Authentication
- **Socket.io** - Real-time communication
- **OpenAI API** - AI chatbot integration
- **Firebase** - Push notifications
- **Resend** - Email services

### External Integrations
- **Google Maps API** - Location services
- **Government APIs** - College and scholarship data
- **Google Analytics** - User engagement tracking
- **Sentry** - Error monitoring

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- MongoDB
- Redis
- OpenAI API key
- Google Maps API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/career-guidance-platform.git
   cd career-guidance-platform
   ```

2. **Install Frontend Dependencies**
   ```bash
   cd frontend
   npm install
   ```

3. **Install Backend Dependencies**
   ```bash
   cd ../backend
   npm install
   ```

4. **Environment Setup**
   ```bash
   # Backend
   cd backend
   cp .env.example .env
   # Edit .env with your configuration
   
   # Frontend
   cd ../frontend
   cp .env.local.example .env.local
   # Edit .env.local with your configuration
   ```

5. **Start Development Servers**
   ```bash
   # Terminal 1 - Backend
   cd backend
   npm run dev
   
   # Terminal 2 - Frontend
   cd frontend
   npm run dev
   ```

6. **Access the Application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - Health Check: http://localhost:5000/health

## 📱 Features in Detail

### Responsive Design
- Mobile-first approach
- Optimized for both web and mobile
- Progressive Web App (PWA) capabilities
- Cross-platform compatibility

### User Experience
- Intuitive navigation
- Smooth animations and transitions
- Accessibility features
- Fast loading times
- Offline functionality

### Security
- JWT-based authentication
- Password encryption
- Rate limiting
- Input validation and sanitization
- CORS protection

### Performance
- Redis caching
- Image optimization
- Code splitting
- Lazy loading
- CDN integration

## 🎨 Design System

### Color Palette
- **Primary**: Blue (#3b82f6) - Trust and reliability
- **Secondary**: Green (#22c55e) - Growth and success
- **Accent**: Yellow (#eab308) - Energy and optimism

### Typography
- **Font**: Inter - Modern and readable
- **Hierarchy**: Clear heading structure
- **Accessibility**: WCAG 2.1 compliant

### Components
- Reusable UI components
- Consistent design patterns
- Mobile-responsive layouts
- Dark mode support (planned)

## 📊 Analytics & Monitoring

### User Analytics
- Google Analytics integration
- User behavior tracking
- Conversion funnel analysis
- A/B testing capabilities

### Performance Monitoring
- Sentry error tracking
- Performance metrics
- Uptime monitoring
- Database query optimization

## 🔧 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user

### Core Features
- `GET /api/aptitude/questions` - Get aptitude questions
- `POST /api/aptitude/submit` - Submit test answers
- `GET /api/colleges` - Get colleges with filters
- `GET /api/career/paths` - Get career paths
- `POST /api/chatbot/chat` - Chat with AI assistant

## 🚀 Deployment

### Frontend Deployment (Vercel)
```bash
cd frontend
npm run build
vercel --prod
```

### Backend Deployment (Railway/Heroku)
```bash
cd backend
npm run build
# Deploy to your preferred platform
```

### Environment Variables
Ensure all required environment variables are set in production:
- Database URLs
- API keys
- JWT secrets
- External service credentials

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Government of India for educational initiatives
- OpenAI for AI capabilities
- Open source community for amazing tools
- Students and educators for feedback

## 📞 Support

For support, email support@careerguide.in or join our community Discord.

## 🔮 Future Roadmap

- [ ] Mobile app development (React Native)
- [ ] Advanced AI features
- [ ] Video mentoring sessions
- [ ] Integration with more government portals
- [ ] Gamification elements
- [ ] Social features and communities
- [ ] Advanced analytics dashboard
- [ ] Multi-language content management

---

**Made with ❤️ for the future of Indian education**
