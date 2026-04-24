# Focus Lock App - Productivity Timer

## Overview
Focus Lock is a Windows Desktop application that helps you stay productive by locking your focus on specific tasks. It tracks your work time, manages a leaderboard, and offers premium membership rewards.

## Features
✅ **Productivity Timer** - Set custom timer durations
✅ **Activity Detection** - Timer only counts when you're actively working (typing/mouse movement)
✅ **Smart Warnings** - Get notified when time is running out
✅ **Add More Time** - Extend your timer with motivational messages
✅ **Leaderboard** - Compete with others and see who's most productive
✅ **Premium Membership** - Unlock special benefits
✅ **Rewards System** - Top performers get free premium time!

## Installation

### Requirements
- Windows 10 or later
- Python 3.8+
- pip (Python package manager)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/manjiladhikari57-del/focus-lock-app.git
   cd focus-lock-app
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the app**
   ```bash
   python app.py
   ```

## How to Use

### 1. Set Your Username
- Click the "Set Name" button
- Enter your username
- Click OK

### 2. Start the Timer
- Set your desired time (in minutes)
- Click "Start Timer"
- Work hard! Your activity is being tracked

### 3. Timer Features
- **Pause**: Pause and resume your timer
- **Stop**: End the session (saves your time to leaderboard)
- **Add Time**: When you get a warning, you can add more time

### 4. Motivational Messages
- "THE TIME IS ABOUT TO FINISH DO YOU WANT TO ADD MORE TIMER?"
- "BRO JUST WORK HARD THATS WHY SHE LEFT YOU ARE YOU SURE YOU WANT TO QUIT?"
- "GOOD YOU ARE DOING GREAT"
- "OK YOUR CHOICE"

### 5. Check Leaderboard
- Go to the "Leaderboard" tab
- See top 10 users by total time spent
- Check your rank

### 6. Get Premium
- Go to the "Premium" tab
- Buy Monthly or Yearly membership
- Top performers get free premium automatically!

## Premium Membership Rewards

- **Top 1**: 2 months free premium
- **Top 2**: 1.5 months free premium
- **Top 3**: 1 month free premium

## Pricing
- Monthly: $9.99
- Yearly: $89.99

## File Structure
```
focus-lock-app/
├── app.py              # Main entry point
├── gui.py              # PyQt5 GUI
├── timer.py            # Timer logic and activity detection
├── leaderboard.py      # Leaderboard management
├── config.py           # Configuration settings
├── requirements.txt    # Python dependencies
├── README.md          # This file
├── user_data.json     # User data (auto-generated)
└── leaderboard.json   # Leaderboard data (auto-generated)
```

## How It Works

### Activity Detection
The app monitors your keyboard and mouse activity. The timer only counts time when you're actively working - typing or moving your mouse.

### Leaderboard System
All users are ranked by total time spent using the app. The top 3 users get free premium membership!

### Data Storage
All user data and leaderboard statistics are saved in JSON files for persistence.

## Future Enhancements
- App-specific locking (lock individual applications)
- Weekly/Monthly challenges
- Social sharing
- Sound notifications
- Dark mode
- Mobile app

## License
MIT License

## Author
Manji Ladhikari

## Support
Having issues? Please create an issue on GitHub or contact support.

---
**Remember: GOOD YOU ARE DOING GREAT!** 💪