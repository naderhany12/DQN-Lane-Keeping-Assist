# 🚗 DQN-Based Lane Keeping Assist (LKA)

## 📌 Project Overview
This project implements a Deep Q-Network (DQN) agent designed to perform Lane Keeping Assistance (LKA). The objective of the agent is to keep a simulated vehicle centered within its lane. The project includes a custom Reinforcement Learning environment and a complete training pipeline using Tensorflow.

## 🛠️ Environment (`LaneKeepingEnv`)
A custom simulation environment was built to train the agent. 
- **State Space:** Continuous values bounded between `[-1, 1]`, representing the vehicle's position relative to the lane center (`0` being the exact center).
- **Action Space:** Discrete (3 actions):
  - `0`: Steer Left
  - `1`: Go Straight
  - `2`: Steer Right
- **Reward Function:** 
  - Positive rewards are given the closer the vehicle is to the center.
  - A heavy penalty (`-10`) is applied if the vehicle drifts off the lane (state > `1` or < `-1`), which also terminates the episode.

## 🧠 Neural Network Architecture
The agent uses a dual-network setup (Policy Network and Target Network) to stabilize training and avoid the moving-target problem.
- **Input Layer:** 1 feature (Vehicle's position).
- **Hidden Layers:** 
  - Fully Connected Layer 1: 64 neurons (ReLU activation)
  - Fully Connected Layer 2: 32 neurons (ReLU activation)
- **Output Layer:** 3 neurons corresponding to the Q-values of the possible actions (Linear activation).

## 📊 Training Details & Results
- **Episodes:** Trained for 300 episodes.
- **Exploration (Epsilon Decay):** Epsilon decayed from `1.0` down to a minimum of `0.24`.
- **Performance:** 
  - The model showed excellent learning progress early on.
  - Reached peak performance between episodes 260 and 280, achieving a total reward of **~195**.
  - Encountered a slight exploration drop/catastrophic forgetting in the final 20 episodes (reward stabilized around 150), which is typical in DQN training and leaves room for future hyperparameter tuning.
 
## 💾 Model Checkpointing & Deployment
To ensure the best policy was preserved, a checkpoint mechanism was integrated:
- **Automatic Checkpointing:** The training loop was configured to automatically save model weights whenever a `total_reward` exceeding **190** was achieved.
- **Optimal Results:** During final fine-tuning, the agent reached a peak reward of **~195.01**, and these optimal weights were successfully saved.
- **Efficient Convergence:** Once the agent demonstrated stable, near-perfect lane-keeping behavior, training was terminated to finalize the model for deployment.

## 🚀 Future Roadmap
As the project matures, the following features are planned to expand the scope and robustness of the agent:
- **Advanced Environment Complexity:** Integrating more dynamic variables into the state space (e.g., vehicle velocity and steering angle) to simulate real-world conditions.
- **Model Scalability:** Testing the current architecture against more complex lane-keeping scenarios, such as curved paths or varied lane widths.
- **Algorithm Comparison:** Experimenting with other RL algorithms (like PPO or A2C) to compare efficiency and stability against the current DQN implementation.
- 
## 💻 Tech Stack
- Python 3.x
- PyTorch (Deep Learning Framework)
- NumPy / Pandas / Matplotlib (Data manipulation and visualization)

## 👤 Author
**Nader Hany**
