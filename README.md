# AI Study Buddy - Smart Flashcard Generator

Transform your study notes into interactive flashcards using AI technology. Built with the MERN stack (MongoDB, Express.js, React.js, Node.js) and integrated with Hugging Face AI for intelligent question generation.

## 🚀 Features

- **AI-Powered Generation**: Convert study notes into relevant quiz questions using advanced AI
- **Interactive Flashcards**: Beautiful flip animations with smooth transitions
- **Study Session Management**: Track progress, review history, and manage your learning
- **Smart Organization**: Categorize, filter, and search through your flashcard collection
- **Responsive Design**: Modern UI that works on all devices
- **Progress Tracking**: Monitor your study progress and review statistics

## 🛠️ Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **Hugging Face API** - AI question generation

### Frontend
- **React.js** - User interface library
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Lucide React** - Icon library
- **React Router** - Client-side routing

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (v16 or higher)
- **MongoDB** (local installation or MongoDB Atlas account)
- **Hugging Face API Key** (for AI question generation)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ai-study-buddy
```

### 2. Install Dependencies

```bash
# Install root dependencies
npm install

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Return to root directory
cd ..
```

### 3. Environment Configuration

#### Backend Environment Variables

Create a `.env` file in the `backend` directory:

```bash
cd backend
cp env.example .env
```

Edit the `.env` file with your configuration:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/ai-study-buddy

# Hugging Face API Configuration
HUGGINGFACE_API_KEY=your_huggingface_api_key_here

# Security
JWT_SECRET=your_jwt_secret_here
CORS_ORIGIN=http://localhost:3000
```

#### Frontend Configuration

The frontend is configured to proxy API requests to `http://localhost:5000` by default.

### 4. Database Setup

#### Option A: Local MongoDB

1. Install MongoDB locally
2. Start MongoDB service
3. Create database: `ai-study-buddy`

#### Option B: MongoDB Atlas (Cloud)

1. Create a MongoDB Atlas account
2. Create a new cluster
3. Get your connection string
4. Update `MONGODB_URI` in your `.env` file

### 5. Hugging Face API Setup

1. Go to [Hugging Face](https://huggingface.co/)
2. Create an account and get your API key
3. Add the API key to your `.env` file

## 🏃‍♂️ Running the Application

### Development Mode

```bash
# Start both backend and frontend concurrently
npm start

# Or run them separately:

# Terminal 1 - Backend
npm run server

# Terminal 2 - Frontend
npm run client
```

### Production Build

```bash
# Build the frontend
npm run build

# Start production server
cd backend
npm start
```

## 📱 Usage

### 1. Generate Flashcards

1. Navigate to the home page
2. Paste your study notes into the text area
3. Configure options (number of questions, category, difficulty)
4. Click "Generate Flashcards"
5. Wait for AI processing

### 2. Study Session

1. Review generated flashcards
2. Click to flip cards and reveal answers
3. Navigate between cards using arrow buttons
4. Track your progress
5. Save important cards for later review

### 3. Manage Saved Cards

1. View all saved flashcards
2. Search and filter by category/difficulty
3. Switch between grid and list views
4. Delete unwanted cards
5. Track review statistics

## 🏗️ Project Structure

```
ai-study-buddy/
├── backend/                 # Express.js server
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── server.js           # Main server file
│   └── package.json        # Backend dependencies
├── frontend/               # React.js application
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── context/        # React context
│   │   ├── App.js          # Main app component
│   │   └── index.js        # Entry point
│   ├── public/             # Static assets
│   └── package.json        # Frontend dependencies
├── package.json            # Root dependencies
└── README.md              # This file
```

## 🔧 API Endpoints

### Flashcards
- `GET /api/flashcards` - Get all flashcards
- `POST /api/flashcards` - Create new flashcard
- `PUT /api/flashcards/:id` - Update flashcard
- `DELETE /api/flashcards/:id` - Delete flashcard
- `PATCH /api/flashcards/:id/review` - Update review count

### AI Generation
- `POST /api/ai/generate-flashcards` - Generate flashcards from text
- `GET /api/ai/health` - AI service health check

## 🎨 Customization

### Styling
- Modify `frontend/src/index.css` for global styles
- Update `frontend/tailwind.config.js` for theme customization
- Edit component-specific CSS in individual component files

### AI Integration
- Update the Hugging Face model in `backend/routes/ai.js`
- Modify question generation logic for different subjects
- Add new AI providers if needed

### Database Schema
- Extend the Flashcard model in `backend/models/Flashcard.js`
- Add new fields and validation rules
- Create additional models for enhanced functionality

## 🚀 Deployment

### Backend Deployment

1. Set environment variables for production
2. Use PM2 or similar process manager
3. Configure reverse proxy (Nginx/Apache)
4. Set up SSL certificates

### Frontend Deployment

1. Build the production version: `npm run build`
2. Deploy to static hosting (Netlify, Vercel, etc.)
3. Update API endpoints for production URLs

### Database Deployment

1. Use MongoDB Atlas for cloud hosting
2. Configure connection pooling
3. Set up automated backups
4. Monitor performance metrics

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# Run all tests
npm run test:all
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues:

1. Check the console for error messages
2. Verify your environment variables
3. Ensure MongoDB is running
4. Check your Hugging Face API key
5. Review the browser's network tab for API errors

## 🔮 Future Enhancements

- User authentication and accounts
- Spaced repetition algorithms
- Export/import functionality
- Collaborative study groups
- Mobile app development
- Advanced analytics and insights
- Multiple AI providers
- Offline support

## 🙏 Acknowledgments

- Hugging Face for AI capabilities
- MongoDB for database technology
- React team for the amazing framework
- Tailwind CSS for the utility-first approach
- Open source community for inspiration

---

**Happy Studying! 🎓✨**
