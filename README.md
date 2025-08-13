# 🚗 Driving School App

A modern, interactive web application for learning driving theory and taking quizzes for both bike and car courses. Built with React and Vite for a smooth, responsive user experience.

## ✨ Features

- **Interactive Learning**: Choose between bike and car courses
- **Dynamic Quizzes**: 10 random questions per course with multiple choice answers
- **Progress Tracking**: Your quiz scores are saved locally and displayed in the navigation
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional interface with smooth animations
- **Video Background**: Engaging hero section with driving video background
- 

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/driving-school-app.git
   cd driving-school-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to see the app in action!

## 📱 How to Use

1. **Home Page**: Explore the courses available (Bike and Car)
2. **Course Selection**: Click on either "Take Bike Quiz" or "Take Car Quiz"
3. **Quiz Taking**: Answer 10 multiple-choice questions
4. **Results**: See your score and percentage
5. **Progress**: Your progress is automatically saved and displayed in the navigation

## 🛠️ Built With

- **React 18** - Frontend framework
- **Vite** - Build tool and development server
- **React Router** - Navigation and routing
- **CSS3** - Styling and animations
- **Local Storage** - Progress tracking

## 📁 Project Structure

```
drivingdemo/
├── public/
│   ├── images/
│   │   ├── bike.jpg
│   │   ├── car.jpg
│   │   └── driving.mp4
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Home.jsx          # Main landing page
│   │   ├── Quiz.jsx          # Quiz component
│   │   ├── Navbar.jsx        # Navigation bar
│   │   ├── Footer.jsx        # Footer component
│   │   └── styles/
│   │       ├── global.css    # Global styles
│   │       └── Home.css      # Home page styles
│   ├── data.js               # Quiz questions and answers
│   ├── App.jsx               # Main app component
│   └── main.jsx              # App entry point
├── package.json
└── vite.config.js
```

## 🎨 Customization

### Adding New Questions
Edit `src/data.js` to add more questions:
```javascript
{
  course: "bike", // or "car"
  question: "Your question here?",
  options: ["Option A", "Option B", "Option C", "Option D"],
  answer: "Correct Option"
}
```

### Styling
- Global styles: `src/components/styles/global.css`
- Home page styles: `src/components/styles/Home.css`

## 📦 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🌐 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to GitHub Pages
1. Add to `package.json`:
   ```json
   {
     "homepage": "https://yourusername.github.io/driving-school-app",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

2. Install gh-pages:
   ```bash
   npm install --save-dev gh-pages
   ```

3. Deploy:
   ```bash
   npm run deploy
   ```

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 👨‍💻 Author

**Your Name**
- GitHub: [@Prabhayya117](https://github.com/Prabhayya117)

## 🙏 Acknowledgments

- React team for the amazing framework
- Vite for the fast build tool
- All contributors and supporters

---

⭐ **Star this repository if you found it helpful!**
