# 🐍 Snake Game using Q-Learning

This project demonstrates how **Q-Learning**, a reinforcement learning algorithm, can be used to train an AI agent to play a simplified version of the classic Snake game. The environment is built using **Pygame**, and the agent learns by interacting with the game, receiving rewards for eating food and penalties for collisions.

The snake explores the environment, updates its Q-table after every move, and gradually learns better actions to maximize its total reward.

---

## 🚀 Features

- 🐍 Simplified Snake game on a 5×5 grid
- 🧠 Q-Learning implementation from scratch
- 🎮 Interactive visualization using Pygame
- 🍎 Random food generation
- 📊 Q-table based learning
- 🎯 Reward and penalty system
- 🔄 Epsilon-greedy exploration strategy
- 👨‍💻 Beginner-friendly Reinforcement Learning project

---

## 🛠️ Technologies Used

- Python 3
- Pygame
- NumPy

---

## 📂 Project Structure

```text
snake-q-learning/
│
├── snake_q_learning.py     # Main game and Q-learning implementation
├── README.md               # Project documentation
└── requirements.txt        # Project dependencies (Optional)
```

---

## ⚙️ How It Works

1. The snake starts at the center of a **5×5 grid**.
2. Food is placed randomly on the grid.
3. The AI selects an action using the **epsilon-greedy strategy**.
4. The snake moves in one of four directions:
   - Up
   - Down
   - Left
   - Right
5. Rewards are assigned:
   - **+10** for eating food
   - **-1** for each normal move
   - **-100** for colliding with a wall or itself
6. The Q-table is updated using the Q-Learning equation.
7. The process repeats over multiple training episodes, allowing the agent to improve its decision-making over time.

---

## 🧠 Q-Learning Overview

Q-Learning is a **model-free reinforcement learning algorithm** that helps an agent learn the best action to take in each state by maximizing cumulative rewards.

### Q-Learning Update Formula

```text
Q(s, a) = Q(s, a) + α × [R + γ × max(Q(s', a')) − Q(s, a)]
```

Where:

- **Q(s, a)** = Current Q-value
- **α (Alpha)** = Learning rate
- **γ (Gamma)** = Discount factor
- **R** = Reward
- **s'** = Next state

---

## 🎮 Game Elements

| Color | Object |
|--------|--------|
| 🟩 Green | Snake |
| 🟥 Red | Food |
| ⬛ Black | Grid Lines |
| ⬜ White | Background |

---

## ▶️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/snake-q-learning.git
```

### Navigate to the project

```bash
cd snake-q-learning
```

### Install dependencies

```bash
pip install pygame numpy
```

### Run the project

```bash
python snake_q_learning.py
```

---

## 📊 Hyperparameters

```python
Learning Rate (α) = 0.1
Discount Factor (γ) = 0.9
Exploration Rate (ε) = 0.2
Episodes = 50
Grid Size = 5 × 5
```

---

## 💬 Example Output

```text
Episode 1 finished with Total Reward: -32
Episode 2 finished with Total Reward: -18
Episode 3 finished with Total Reward: 5
...
Episode 50 finished with Total Reward: 42
```

As training progresses, the total reward generally improves as the agent learns a better policy.

---

## 📚 Concepts Covered

- Reinforcement Learning
- Q-Learning
- Markov Decision Process (MDP)
- Exploration vs Exploitation
- Reward Function
- State Representation
- Action Selection
- NumPy
- Pygame

---

## 🎯 Learning Outcomes

This project helps you understand:

- The fundamentals of Reinforcement Learning
- How Q-Learning updates a Q-table
- How an AI agent learns through trial and error
- Designing reward-based learning systems
- Building AI-powered games using Python
- Visualizing reinforcement learning with Pygame

---

## 🔮 Future Improvements

- Increase the grid size
- Train the agent for more episodes
- Save and load the trained Q-table
- Add score tracking
- Improve state representation
- Implement Deep Q-Networks (DQN)
- Add obstacles and different difficulty levels
- Visualize training statistics using Matplotlib

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👩‍💻 Author

**Preethi Yadav**

If you found this project helpful, consider giving it a ⭐ on GitHub!
