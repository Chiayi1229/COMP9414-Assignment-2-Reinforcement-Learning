# COMP9414-Assignment-2-Reinforcement-Learning
Reinforcement Learning project implementing and comparing Q-learning and SARSA in a grid world environment (UNSW COMP9414).

This project implements and evaluates reinforcement learning algorithms in a grid world environment.

Algorithms used:
- Q-learning
- SARSA

Course: COMP9414 Artificial Intelligence  
University: UNSW (University of New South Wales)

---

## Environment

Grid world configuration:

- Grid size: 11 × 11
- Obstacles: L-shaped and cross-shaped patterns
- Target position: (10, 10)

Reward settings:

- +25 for reaching the target
- -10 for hitting obstacles
- -1 for each step

---

## Task 1: Q-learning Implementation

Implemented a Q-learning agent to learn optimal policies in the grid world environment.

The agent learns by interacting with the environment and updating Q-values based on received rewards.

---

## Task 2: SARSA Training and Evaluation

Implemented a SARSA agent and evaluated its performance in the same environment.

The goal is to compare how SARSA behaves compared to Q-learning during training.

---

## Task 3: Q-learning with Teacher Guidance

In this task, the Q-learning agent trained in Task 1 is used as a teacher.

The trained agent provides guidance to a new Q-learning student agent during learning.

This experiment explores how teacher guidance affects learning performance.

---

## Task 4: SARSA with Teacher Guidance

The SARSA agent trained in Task 2 is used as a teacher to guide a new SARSA student agent.

This setup evaluates the impact of teacher accuracy and availability on SARSA learning performance.

---

## Results Analysis

### Success Rate

From the success rate heatmap:

- When teacher accuracy is high (above 0.7) and availability is moderate to high (0.5–0.7), SARSA achieves the best performance.
- The highest success rate observed is **94.2% (A=0.5, Acc=1.0)**.
- When teacher accuracy is high but availability is too high (Acc=1.0, A=1.0), the success rate drops to **67.8%**.
- When teacher availability is low (A=0.1), improvements in accuracy lead to only small gains in success rate.

This suggests that excessive teacher intervention may negatively impact learning balance.

---

### Average Reward

The best average reward occurs when teacher accuracy is high and availability is moderate:

- Example: **Acc=1.0, A=0.5 → Avg Reward = -5.82**

Poor performance occurs when:

- Teacher availability is high but accuracy is low
- Example: **A=1.0, Acc=0.1 → Avg Reward = -166.54**

This indicates that incorrect guidance provided too frequently can significantly harm learning.

SARSA appears to be more sensitive to incorrect information compared to Q-learning.

---

### Learning Speed

Observed learning speed:

- Best configurations reach around **0.04**
- Most results fall between **0.02 – 0.04**

SARSA shows relatively stable learning speed across different teacher intervention settings.

However, convergence is influenced by variations in success rate and reward.

---

## Technologies Used

- Python
- Reinforcement Learning
- Q-learning
- SARSA
