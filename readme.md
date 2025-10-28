# Hangman Game 🎮

A classic word-guessing Hangman game built with Python. Guess the word letter by letter before you run out of chances!

## 🎯 Features

- **Multiple Word Categories**
  - 🍎 Fruits (apple, banana, mango, strawberry)
  - 🌍 Countries (Italy, Japan, France, Australia, Brazil)
  - 🍕 Food Items (pizza, sushi, croissant, burger, pasta)
  - 💻 Electronic Devices (laptop, smartphone, tablet, etc.)
- Category hints for each word
- 7 chances to guess the word
- Visual feedback with blanks and revealed letters
- Replay functionality
- Random word selection for variety

<div align="center">

### Don't want to clone? No problem! Run it instantly:

[![Open in Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-green?style=for-the-badge&logo=github)](https://codespaces.new/sridharchinthaparthi/hangman-game)

**Perfect for:**
- 📱 Mobile browsing - Test from your phone!
- ⚡ Quick exploration - No setup required
- 🧪 Experimentation - Fork and modify

</div>

## 📋 Prerequisites

- Python 3.10 installed on your system

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/sridahrchinthaparthi/hangman-game.git
```

2. Navigate to the project directory:
```bash
cd hangman-game
```

3. Run the game:
```bash
python hangman.py
```

## 🎮 How to Play

1. **Start the game** - The program will randomly select a word
2. **Read the hint** - You'll get a category hint (fruit, country, food, or device)
3. **See the blanks** - Underscores represent each letter in the word
4. **Guess letters** - Enter one letter at a time
5. **Win or lose**:
   - ✅ Win by guessing all letters before running out of chances
   - ❌ Lose after 7 wrong guesses (you're hanged!)
6. **Play again** - Choose to play another round or exit

## 📸 Example Gameplay

```
---------Welcome to Hangman Game------
HINT: It is a fruit name..
_ _ _ _ _

Enter a char: a
a _ _ _ _
Chances Left: 7

Enter a char: p
a p p _ _
Chances Left: 7

Enter a char: l
a p p l _
Chances Left: 7

Enter a char: e
a p p l e
---------you won!!..🎉🎉🏆🏆-------
```

## 💻 Code Overview

```python
import random

def hangman():
    # Word categories
    fruits = ["apple","banana","mango","strawberry"]
    countries = ["italy","japan","france","australia","brazil"]
    food_items = ["pizza","sushi","croissant","burger","pasta"]
    electronic_devices = ["laptop","smartphone","tablet","smartwatch",
                          "headphones","camera","television","router",
                          "speaker","monitor"]
    
    # Game logic with 7 chances
    # Hint system based on category
    # Letter guessing mechanism
    # Win/lose conditions
    # Replay option
```

## 🎲 Word Bank

The game includes **24 words** across 4 categories:

| Category | Count | Examples |
|----------|-------|----------|
| 🍎 Fruits | 4 | apple, banana, mango, strawberry |
| 🌍 Countries | 5 | Italy, Japan, France, Australia, Brazil |
| 🍕 Food | 5 | pizza, sushi, croissant, burger, pasta |
| 💻 Electronics | 10 | laptop, smartphone, tablet, camera |

## 🛠️ Future Enhancements

- [ ] Add difficulty levels (easy, medium, hard)
- [ ] Implement ASCII art for hangman visualization
- [ ] Add more word categories (animals, sports, etc.)
- [ ] Include a scoring system
- [ ] Add multiplayer mode
- [ ] Create a GUI version using Tkinter or Pygame
- [ ] Add sound effects and animations
- [ ] Include word definitions after game ends

## 🎯 Game Rules

- You have **7 chances** to guess the word
- Each wrong guess reduces your chances by 1
- Correct guesses reveal all instances of that letter
- Win by completing the word before chances run out
- The game provides category hints to help you

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/sridahrchinthaparthi/hangman-game/issues).

### Steps to Contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

**Sridhar Chinthaparthi**
- Email: sridhar.chinthaparthi@gmail.com
- GitHub: [@sridharchinthaparthi](https://github.com/sridharchinthaparthi)

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

## ⭐ Show your support

Give a ⭐️ if you enjoyed playing this game!

---

**Happy Gaming! 🎮 Good luck guessing! 🍀**