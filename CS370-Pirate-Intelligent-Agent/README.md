# Reinforcement Learning Pirate Agent

**CS 370 – Current and Emerging Trends in Computer Science | Southern New Hampshire University**

This project implements a Deep Q-Learning (DQN) agent in Python that learns to navigate an 8 × 8 maze and reach a treasure location. The agent receives rewards and penalties based on its decisions and uses a neural network to estimate the value of each possible action.

## Technologies and skills
- Python, Jupyter Notebook, NumPy, TensorFlow, Keras, and Matplotlib
- Reinforcement learning and neural networks
- Epsilon-greedy exploration, experience replay, and target-network updates
- Algorithm implementation, debugging, and behavioral validation

## Project files

| File | Purpose |
|---|---|
| `Jarod_Jecas_Project 2.ipynb` | Completed notebook containing the agent, training loop, and saved results |
| `TreasureMaze.py` | Maze environment, actions, and reward logic |
| `GameExperience.py` | Experience replay and training data |
| `requirements.txt` | Dependencies from the saved Python 3.11 environment |

## Run locally

Using Python 3.11, open a terminal in the project directory:

```bash
python -m venv .venv
```

Activate the environment (`source .venv/bin/activate` on Linux/WSL or `.venv\Scripts\Activate.ps1` on Windows PowerShell), then install dependencies:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `Jarod_Jecas_Project 2.ipynb`, select the environment's Python kernel, and run the cells in order. The first notebook cell also installs the listed dependencies.

## Results

The saved notebook reports:
- 100% rolling win rate at epoch 424
- Mean training loss of 0.0021 at the final reported epoch
- Training completed in approximately 215 seconds
- Passing completion check for all eligible starting cells
- Successful navigation from the starting position (0, 0)

These results describe the recorded run on the supplied maze, not a guarantee of performance on an unseen maze or of finding the shortest possible path. Training results and runtime may vary.

## Portfolio reflection

### What code was I given, and what code did I create?

I was provided with starter code containing the maze environment, experience replay class, neural network framework, evaluation functions, and the structure of the training function. My main contribution was completing the `qtrain` function so that the pirate could learn through interaction with the maze. I implemented the training loop, randomized starting locations, epsilon-greedy action selection, transition storage, training from replay batches, periodic target-network synchronization, and a step limit to prevent episodes from running indefinitely. I used the completion check and a specific starting position to evaluate whether the trained agent could successfully reach the treasure.

### What do computer scientists do, and why does it matter?

Computer scientists use algorithms, mathematical concepts, and software to solve problems and improve how technology works. This project showed me how an intelligent system can learn from feedback rather than relying on hard-coded directions. These concepts matter because they can be applied to robotics, navigation, automation, and other systems that need to make decisions based on changing conditions. Computer scientists also need to ensure their solutions are reliable, efficient, and appropriate for the people who use them.

### How do I approach a problem as a computer scientist?

I begin by identifying the problem, requirements, and constraints. I then break the problem into smaller components and determine how those components interact. For this project, that meant separating the maze environment, the agent's decisions, the reward system, training, and evaluation. I implemented the missing logic, examined the training output, and used behavioral checks to verify the results. This approach helps me identify errors, improve a solution incrementally, and explain why a particular design works.

### What are my ethical responsibilities to the end user and the organization?

My responsibilities include protecting user data, developing trustworthy software, reducing avoidable risks, and communicating the limitations of a system honestly. When developing AI systems, I should test them under different conditions, consider unintended outcomes, and avoid making claims that exceed the available evidence. I should also follow organizational security and privacy policies, respect intellectual property, and document my decisions. In this project, the training and completion results demonstrate the agent's performance within a specific maze, but they do not establish that it is safe or reliable in a real-world environment.

## Acknowledgments

This project builds on course-provided starter code. OpenAI's ChatGPT assisted with reviewing the saved notebook and preparing supporting documentation and this README. The reported results come from the saved notebook output.
