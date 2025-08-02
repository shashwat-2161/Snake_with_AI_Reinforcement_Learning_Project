# Snake Game AI - Reinforcement Learning Project

This project implements a Deep Q-Learning agent that learns to play the classic Snake game using reinforcement learning. The agent interacts with the game environment, learns from its experiences, and improves its gameplay over time.

## Features

- **Deep Q-Network (DQN):** Uses a neural network to approximate Q-values for state-action pairs.
- **Experience Replay:** Stores game experiences in memory and samples random batches for training.
- **Short-term and Long-term Training:** Trains on both immediate and replayed experiences.
- **Live Plotting:** Visualizes training progress with scores and mean scores.
- **Game Environment:** Built with Pygame for rendering and interaction.

## Project Structure

```
Snake-with-AI/
│
├── agent.py      # RL agent logic and training loop
├── game.py       # Snake game environment (Pygame)
├── model.py      # Neural network and Q-learning trainer
├── helper.py     # Plotting utilities
├── model/        # Saved model weights
└── README.md     # Project documentation
```

## How It Works

1. **Agent Initialization:** The agent starts with random actions to explore the environment.
2. **State Representation:** The agent observes the game state (snake position, direction, food location, dangers).
3. **Action Selection:** Uses an epsilon-greedy policy to balance exploration and exploitation.
4. **Reward System:** Positive reward for eating food, negative for collisions, zero otherwise.
5. **Training:** The agent trains its neural network using both short-term (current step) and long-term (replay memory) experiences.
6. **Model Saving:** The best-performing model is saved automatically.

## Getting Started

### Requirements

- Python 3.7+
- Pygame
- PyTorch
- Matplotlib
- IPython

Install dependencies:

```sh
pip install pygame torch matplotlib ipython
```

### Run Training

```sh
python agent.py
```

The training loop will start, and you will see live plots of the agent's performance.

## Files Overview

- **agent.py:** Contains the `Agent` class and the main training loop.
- **game.py:** Implements the Snake game logic and rendering.
- **model.py:** Defines the neural network (`Linear_QNet`) and the Q-learning trainer (`QTrainer`).
- **helper.py:** Provides plotting functions for training visualization.

## Customization

- Adjust hyperparameters like `MAX_MEMORY`, `BATCH_SIZE`, and `LR` in `agent.py` for different training behaviors.
- Modify the reward structure in `game.py` to experiment with agent incentives.

## References

- [Deep Q-Learning](https://www.nature.com/articles/nature14236)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
