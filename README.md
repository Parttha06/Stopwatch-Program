# ⏱️ Stopwatch Program

A fully functional Stopwatch application built with HTML, CSS, and JavaScript. Track time with precision, record lap times, and manage your timing needs with ease!

## ✨ Features

- ▶️ **Start/Stop Button** - Control timing with a single button
- 🔄 **Reset Function** - Clear the timer and start fresh
- 🏁 **Lap Times** - Record and display multiple lap times
- ⚡ **Precise Timing** - Accurate time tracking
- 🎨 **Clean Interface** - Easy-to-read display
- 📱 **Responsive Design** - Works on all devices

## 🛠️ Built With

- **HTML5** - Structure and layout
- **CSS3** - Styling and visual design
- **JavaScript** - Timer logic and functionality

## 📂 Project Structure

```
stopwatch/
│
├── index.html          # Main HTML file
├── style.css           # Styling
├── script.js           # Stopwatch logic
└── README.md           # Project documentation
```

## 💻 How It Works

### Stopwatch Logic
```javascript
let startTime = 0;
let elapsedTime = 0;
let timerInterval;
let isRunning = false;

function startStop() {
    if (!isRunning) {
        startTime = Date.now() - elapsedTime;
        timerInterval = setInterval(updateTime, 10);
        isRunning = true;
    } else {
        clearInterval(timerInterval);
        isRunning = false;
    }
}

function updateTime() {
    elapsedTime = Date.now() - startTime;
    
    let hours = Math.floor(elapsedTime / (1000 * 60 * 60));
    let minutes = Math.floor((elapsedTime / (1000 * 60)) % 60);
    let seconds = Math.floor((elapsedTime / 1000) % 60);
    let milliseconds = Math.floor((elapsedTime % 1000) / 10);
    
    display.textContent = 
        `${pad(hours)}:${pad(minutes)}:${pad(seconds)}:${pad(milliseconds)}`;
}

function reset() {
    clearInterval(timerInterval);
    elapsedTime = 0;
    isRunning = false;
    display.textContent = "00:00:00:00";
    laps = [];
}

function recordLap() {
    if (isRunning) {
        const lapTime = display.textContent;
        laps.push(lapTime);
        displayLaps();
    }
}

function pad(number) {
    return number < 10 ? '0' + number : number;
}
```

### Key Concepts

- **`Date.now()`** - Gets current timestamp in milliseconds
- **`setInterval()`** - Updates display every 10ms for smooth counting
- **`clearInterval()`** - Stops the timer
- **Array** - Stores lap times
- **Time Calculation** - Converts milliseconds to hours:minutes:seconds:milliseconds

## 🎯 Getting Started

### Prerequisites
- A web browser (Chrome, Firefox, Safari, etc.)
- A code editor (VS Code, Sublime Text, etc.)

### Installation

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/stopwatch.git
```

2. Navigate to the project directory
```bash
cd stopwatch
```

3. Open `index.html` in your browser
```bash
# On Windows
start index.html

# On Mac
open index.html

# On Linux
xdg-open index.html
```

Or simply drag and drop the `index.html` file into your browser!

## 🎮 How to Use

1. **Start Timer**: Click the "Start" button to begin timing
2. **Record Lap**: Click "Lap" while running to record a lap time
3. **Pause**: Click "Stop" to pause the timer
4. **Resume**: Click "Start" again to continue from where you paused
5. **Reset**: Click "Reset" to clear everything and start over

## 🏃 Lap Times Feature

The lap times feature allows you to:
- Record multiple lap times during a single timing session
- View all recorded laps in a list
- Compare lap times to see improvements
- Clear lap history with reset

```javascript
// Example lap times display
Lap 1: 00:00:15:45
Lap 2: 00:00:32:18
Lap 3: 00:00:48:92
```

## 🎨 Customization

Enhance your stopwatch:
- **Color schemes** - Change button and display colors
- **Fonts** - Use digital-style fonts (Orbitron, Digital-7)
- **Backgrounds** - Add gradients or images
- **Animations** - Add button press effects
- **Sound effects** - Add beep for lap recording
- **Layout** - Modify button placement and sizes

## 📚 What I Learned

This project helped me understand:
- ✅ Working with timestamps and time calculations
- ✅ `setInterval()` and `clearInterval()` for timing
- ✅ State management (tracking if timer is running)
- ✅ Arrays for storing lap times
- ✅ String formatting with leading zeros
- ✅ Event handling for multiple buttons
- ✅ DOM manipulation for dynamic content

## 🔮 Future Enhancements

Ideas to level up your stopwatch:
- 📊 **Lap Statistics** - Show fastest, slowest, and average lap
- 💾 **Save Sessions** - Store timing data in localStorage
- 🏆 **Personal Bests** - Track and display best times
- 📤 **Export Data** - Download lap times as CSV
- 🎨 **Themes** - Dark mode, sport-specific themes
- 🔊 **Audio Cues** - Beeps for start/stop/lap
- ⏲️ **Countdown Mode** - Set target time with alerts
- 📈 **Visual Progress** - Circular progress bar
- 🎯 **Split Times** - Show time differences between laps
- 📱 **Fullscreen Mode** - Bigger display for visibility
- ⌨️ **Keyboard Shortcuts** - Space to start/stop, L for lap
- 🌐 **Share Times** - Share your best times on social media

## 🏃‍♂️ Use Cases

Perfect for:
- 🏃 Running and track workouts
- 🏊 Swimming lap times
- 🚴 Cycling intervals
- 🏋️ Workout timing and rest periods
- 🎮 Speedrun timing for games
- 🍳 Cooking and baking timing
- 🎓 Study session tracking
- 🏆 Sport competitions and races
- 💪 Fitness challenges

## 📊 Time Display Format

The stopwatch displays time in the format:
```
HH:MM:SS:MS
│  │  │  └─ Milliseconds (00-99)
│  │  └──── Seconds (00-59)
│  └─────── Minutes (00-59)
└────────── Hours (00-∞)
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Partha Biswas**

- GitHub: [@Parttha06](https://github.com/Parttha06)
- LinkedIn: [Partha Biswas](https://www.linkedin.com/in/partha-biswass)

## 🙏 Acknowledgments

- Inspired by professional sports timing systems
- Built as part of my JavaScript learning journey
- Great for understanding time-based programming

## ⭐ Show Your Support

Give a ⭐️ if this project helped you track your time better!

---

<div align="center">
Made with ❤️ and perfect precision by Partha Biswas

⏱️ Every millisecond counts! ⏱️
</div>
