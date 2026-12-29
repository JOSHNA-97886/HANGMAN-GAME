# 🎮 Hangman Game Using Reinforcement Learning

## 📌 Project Overview

This project implements the classic Hangman word-guessing game using Python and Reinforcement Learning.

It uses the Q-Learning algorithm to train an agent to guess hidden words by interacting with the game environment and learning from rewards and penalties.

## 🎯 Project Objectives

- Develop a Hangman game using Python.
- Understand Reinforcement Learning concepts.
- Implement the Q-Learning algorithm.
- Train an agent to make intelligent guesses.
- Apply reward and penalty mechanisms.
- Improve decision-making through repeated interactions.

## 🛠️ Technologies Used

- 🐍 Python
- 🔢 NumPy
- 🎲 Random Module
- ☁️ Google Colab
- 🧠 Reinforcement Learning
- ⚙️ Q-Learning Algorithm

## 📝 Project Description

Hangman is a word-guessing game in which the player attempts to identify a hidden word by guessing letters.

In this project, a Q-Learning agent interacts with the Hangman environment. The agent selects letters from A to Z and receives rewards or penalties depending on its guesses.

The agent is trained for **1,000 episodes** using a Q-table to store state-action values.

## 📚 Dataset / Word List

The project uses a predefined list of words:

- Python
- Hangman
- Reinforcement
- Learning

A random word is selected for each episode.

## 🧠 Algorithm Used: Q-Learning

Q-Learning is a model-free Reinforcement Learning algorithm that helps an agent learn the best actions through interaction with an environment.

### Q-Learning Formula

\[
Q(s,a) \leftarrow (1-\alpha)Q(s,a)+\alpha[r+\gamma\max Q(s',a')]
\]

**Where:**

- Q(s,a) = Current state-action value
- α = Learning rate (0.1)
- γ = Discount factor (0.9)
- r = Reward received
- s = Current state
- s' = Next state

## ⚙️ Implementation Steps

1. Import the required Python libraries.
2. Create the Hangman environment.
3. Define the word list.
4. Initialize the hidden word and six allowed incorrect attempts.
5. Create the Q-Learning agent.
6. Define possible actions using letters A to Z.
7. Implement the epsilon-greedy strategy.
8. Train the agent for 1,000 episodes.
9. Update Q-values based on rewards.
10. Test the trained agent and display the result.

## 🎁 Reward and Penalty System

| Action | Reward |
|---|---:|
| ✅ Correct letter guess | +1 |
| ❌ Incorrect letter guess | -1 |
| 🔁 Repeated letter guess | -1 |
| 🏆 Complete the word | +10 |

## 📊 Model Parameters

| Parameter | Value |
|---|---:|
| Learning Rate (Alpha) | 0.1 |
| Discount Factor (Gamma) | 0.9 |
| Exploration Rate (Epsilon) | 0.2 |
| Training Episodes | 1,000 |
| Allowed Incorrect Attempts | 6 |

## 🏆 Results

The agent is trained through 1,000 episodes and then tested in the Hangman environment.

The notebook displays:

- Selected word's partially revealed state.
- Letter guessed by the agent.
- Updated game state.
- Reward received.
- Final result: Agent WON or Agent LOST.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `Hangman_Game.ipynb` in Google Colab or Jupyter Notebook.
3. Run all cells in sequence.
4. Allow the agent to complete its training.
5. Observe the agent's guesses and final game result.

## 🔮 Future Enhancements

- Add more words to the word list.
- Increase the number of training episodes.
- Improve the Q-Learning strategy.
- Introduce epsilon decay.
- Calculate and visualize the agent's win rate.
- Develop a graphical user interface.
- Compare different Reinforcement Learning algorithms.

## 💡 Conclusion

This project demonstrates the application of Reinforcement Learning in a word-guessing game. By implementing Q-Learning, the agent interacts with the Hangman environment and updates its Q-values based on rewards and penalties.

## 👩‍💻 Author

**Joshna**

GitHub: [JOSHNA-97886](https://github.com/JOSHNA-97886)
