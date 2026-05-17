# 🎮 Pong Game

A classic Pong game built with **HTML**, **CSS**, and **JavaScript**. Play against a computer AI opponent in this nostalgic arcade game!

## Features

✨ **Game Mechanics**
- Bouncing ball with realistic physics
- Paddle collision detection with spin mechanics
- Wall collision for top and bottom boundaries
- Computer AI opponent with adjustable difficulty
- Real-time scoreboard

🎮 **Controls**
- **Mouse**: Move your paddle by following your mouse Y-position
- **Arrow Keys**: Press ↑ (Up) and ↓ (Down) to control the left paddle
- **Spacebar**: Start/Restart the game

🎨 **Visual Design**
- Modern gradient background with purple/blue theme
- Neon glow effects on paddles and ball
- Smooth animations and responsive canvas
- Clean, intuitive UI with instructions

## How to Play

1. Open `index.html` in your web browser
2. Press **Spacebar** to start the game
3. Move your left paddle using your mouse or arrow keys
4. Score points by getting the ball past the computer's paddle
5. The computer controls the right paddle - try to outsmart it!

## Game Rules

- The ball bounces off the top and bottom walls
- Paddles bounce the ball back towards the opponent
- If the ball goes past your paddle, the opponent scores a point
- If the ball goes past the opponent's paddle, you score a point
- Hit the ball at different heights on your paddle to add spin!

## File Structure

```
pong-game/
├── index.html      # Game HTML structure
├── style.css       # Styling and visual effects
├── script.js       # Game logic and mechanics
└── README.md       # This file
```

## Technical Details

### Game Objects
- **Player Paddle**: Left side, controlled by mouse/keyboard
- **Computer Paddle**: Right side, controlled by AI
- **Ball**: Center, bounces around the court with physics

### Collision Detection
- Ball-to-wall collision detection
- Ball-to-paddle collision with realistic physics
- Paddle boundary checking to keep paddles on screen

### AI Opponent
- Computer paddle follows ball position intelligently
- Adjustable speed for difficulty tuning
- Realistic gameplay without being unbeatable

## Browser Compatibility

Works on all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS3 Gradients

## Tips for Playing

💡 **Beginners**
- Use the arrow keys for easier, more precise control
- Try to hit the ball in the center of your paddle for predictable bounces
- Watch the ball's angle to anticipate where it will go

🎯 **Advanced**
- Hit the ball at the edges of your paddle to add spin
- Use spin to create unpredictable trajectories
- Position your paddle ahead of time to catch angled shots

## Future Enhancements

Possible improvements for future versions:
- [ ] Difficulty levels (Easy, Medium, Hard)
- [ ] Two-player multiplayer mode
- [ ] Sound effects and background music
- [ ] Ball speed increases as rallies get longer
- [ ] Mobile touch controls
- [ ] Leaderboard system
- [ ] Different game modes

## License

Feel free to use, modify, and distribute this game!

---

**Enjoy the game! 🎉**

Can't beat the computer? Keep trying - every loss makes you better! 🚀
