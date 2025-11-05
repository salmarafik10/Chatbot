# 💬 Chatbot Application - Physical Therapy Center

A modern, interactive chatbot application built with React for a physical therapy and rehabilitation center. This chatbot provides intelligent customer support, answers questions about services, business hours, and helps users book appointments.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Components](#components)
- [API Integration](#api-integration)
- [Contributing](#contributing)

## ✨ Features

- **Interactive Chat Interface**: Modern, user-friendly chat UI with smooth animations
- **Image Support**: Users can upload and send images along with their messages
- **AI-Powered Responses**: Integrated with Google's Gemini API for intelligent responses
- **Company Information**: Pre-loaded with comprehensive information about services, pricing, and business hours
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Auto-scroll**: Automatically scrolls to latest messages
- **Error Handling**: Graceful error handling with user-friendly messages
- **Toggle Interface**: Easy show/hide chatbot with smooth transitions

## 🛠 Tech Stack

- **React** 19.1.0 - UI library
- **React DOM** 19.1.0 - DOM rendering
- **React Scripts** 5.0.1 - Build tooling
- **Google Gemini API** - AI chatbot backend
- **CSS3** - Styling with modern features (gradients, animations, etc.)
- **Material Symbols** - Icon library

## 📁 Project Structure

```
Chatbot/
├── public/
│   ├── index.html          # Main HTML file
│   ├── favicon.ico         # App icon
│   └── manifest.json       # PWA manifest
├── src/
│   ├── components/
│   │   ├── Chatbot.js      # Main chatbot component
│   │   ├── ChatbotIcon.js  # Chatbot icon SVG component
│   │   ├── ChatForm.js     # Input form with image upload
│   │   ├── ChatMessage.js  # Individual message component
│   │   ├── companyinfo.js  # Company information data
│   │   └── chatbot.css     # Chatbot styles
│   ├── App.js              # Root component
│   ├── index.js            # Entry point
│   └── index.css           # Global styles
├── package.json            # Dependencies and scripts
└── README.md              # This file
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Chatbot
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   Create a `.env` file in the root directory:
   ```env
   REACT_APP_API_URL=your_gemini_api_endpoint
   ```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory with your API endpoint:

```env
REACT_APP_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY
```

### Company Information

Edit `src/components/companyinfo.js` to customize:
- Business hours
- Services and pricing
- Contact information
- Social media links
- Address and location

## 💻 Usage

### Development Mode

```bash
npm start
```

Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Build for Production

```bash
npm run build
```

Builds the app for production to the `build` folder.

### Run Tests

```bash
npm test
```

Launches the test runner in interactive watch mode.

## 🧩 Components

### Chatbot.js
Main component that manages:
- Chat history state
- Show/hide chatbot toggle
- API communication with Gemini
- Auto-scrolling functionality
- Message formatting and display

### ChatForm.js
Handles user input:
- Text message input
- Image upload and preview
- Form submission
- Input validation

### ChatMessage.js
Displays individual messages:
- User and bot message styling
- Image display within messages
- Error message highlighting
- Conditional rendering based on message type

### ChatbotIcon.js
SVG icon component for the chatbot avatar.

### companyinfo.js
Contains structured company information:
- Service descriptions and pricing
- Business hours
- Contact details
- Social media links
- Location information

## 🔌 API Integration

The chatbot integrates with Google's Gemini API for generating responses. The API:
- Accepts chat history as context
- Supports text and image inputs
- Returns formatted responses
- Handles errors gracefully

### API Request Format

```javascript
{
  contents: [
    {
      role: "user",
      parts: [
        { text: "User message" },
        // Optional image part
        {
          inline_data: {
            mime_type: "image/jpeg",
            data: "base64_encoded_image"
          }
        }
      ]
    }
  ]
}
```


## 🎨 Features in Detail

### Image Upload
- Users can attach images to their messages
- Image preview before sending
- Support for multiple image formats
- Base64 encoding for API transmission

### Chat History
- Maintains conversation context
- Includes hidden system prompts with company info
- Unique message IDs for React keys
- Error state tracking

### UI/UX
- Smooth animations and transitions
- Auto-scroll to latest messages
- Loading states ("Thinking..." indicator)
- Error message styling
- Responsive design

## 📝 Available Scripts

- `npm start` - Start development server
- `npm test` - Run tests
- `npm run build` - Build for production
- `npm run eject` - Eject from Create React App (one-way operation)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request



## 👨‍💻 Author

Built for a physical therapy center in Rabat, Morocco.

## 🔗 Links

- **LinkedIn**: https://www.linkedin.com/in/salma-rafik-7655992b5
---

**Note**: Make sure to set up your `.env` file with the correct API endpoint before running the application.

⭐ N'hésitez pas à donner une étoile si ce projet vous a aidé !
