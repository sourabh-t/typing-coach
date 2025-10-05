# Typing Coach

A C++ typing practice application that helps users improve their typing speed and accuracy.

## Features
- Real-time typing feedback with color coding
- Typing statistics (WPM, accuracy)
- Session reports
- Interactive commands
- Word suggestions

## Files
- `main.cpp` - Main application logic
- `trie.h/cpp` - Trie data structure implementation
- `words.txt` - Dictionary file (required)

## Building
```bash
g++ -std=c++17 main.cpp trie.cpp -o TypingCoach
```

## Commands
- `/stats` - View session statistics
- `/help` - Show help menu
- `/debug` - Test dictionary lookup
- `exit` - End session
