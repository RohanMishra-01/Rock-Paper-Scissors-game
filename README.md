# Stone Paper Scissor Game

A simple command-line based Stone Paper Scissor game built with Python. The user plays against the computer, which makes a random move each round.

---

## Project Structure

    stone-paper-scissor/
    │
    ├── main.py               # Entry point — runs the main menu loop
    ├── stone.py              # Logic for when user picks Stone
    ├── paper.py              # Logic for when user picks Paper
    ├── scissor.py            # Logic for when user picks Scissor
    ├── computer_choice.py    # Randomly generates the computer's move
    └── utils.py              # Shared data — list of possible moves

---

## Features

- **Stone, Paper, Scissor** — Full game logic for all three choices
- **Random Computer Move** — Computer picks randomly each round
- **Result Display** — Shows both choices and the result after every round
- **Replay** — Keep playing rounds until you choose to exit

---

## Getting Started

### Prerequisites

- Python 3.x installed on your system

### Installation

1. Clone the repository:

        git clone https://github.com/RohanMishra-01/stone-paper-scissor.git
        cd stone-paper-scissor

2. Run the program:

        python main.py

No external dependencies required — pure Python!

---

## Usage

On running `main.py`, you will see an interactive menu:

    --------------------MENU--------------------

    1. Stone
    2. Paper
    3. Scissor
    4. Exit

    Enter your choice:

Enter a number, and the result will be displayed like this:

    User choice: Stone
    Computer Choice: Scissor

    Result: You Won!!

---

## Game Rules

| User Choice | Computer Choice | Result        |
|-------------|-----------------|---------------|
| Stone       | Scissor         | User Wins     |
| Stone       | Paper           | Computer Wins |
| Stone       | Stone           | Tie           |
| Paper       | Stone           | User Wins     |
| Paper       | Scissor         | Computer Wins |
| Paper       | Paper           | Tie           |
| Scissor     | Paper           | User Wins     |
| Scissor     | Stone           | Computer Wins |
| Scissor     | Scissor         | Tie           |

---

## Data Storage

    utils.py holds the list of all valid moves:

| Variable       | Purpose                              |
|----------------|--------------------------------------|
| `possibilities`| List of moves: stone, paper, scissor |

---

## Future Improvements

- [ ] Add a score tracker across multiple rounds
- [ ] Add a best-of-3 or best-of-5 mode
- [ ] Show the computer's move with a delay for suspense
- [ ] Build a GUI using Tkinter

---

## Contributing

Contributions are welcome. Feel free to fork the repo and submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

---

## Author

Developed by [Rohan Mishra](https://github.com/RohanMishra-01)
