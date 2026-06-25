# CSCN8020 Assignment 2 - Reinforcement Learning Programming

## Student Information
- **Full Name:** [Abdalla Mohamed]
- **Student ID:** [9089339]
- **Course:** CSCN8020 - Reinforcement Learning Programming

## Project Summary
This project implements Q-Learning on the Taxi-v3 Gymnasium environment. The agent learns to navigate a taxi grid, pick up a passenger, and drop the passenger at the correct destination. The notebook includes object-oriented Python code, reward and step tracking, policy evaluation, hyperparameter experiments, result interpretation, logging, and plots.

## Q-Learning Description
Q-Learning is an off-policy temporal-difference Reinforcement Learning algorithm. It learns a Q-table containing the expected long-term value of taking each action in each state. The agent uses epsilon-greedy action selection during training and a greedy policy during evaluation.

## How to Run
1. Clone the repository:
   ```bash
   git clone 
   cd CSCN8020_Assignment2
   ```
2. Create and activate a virtual environment.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Run `CSCN8020_Assignment2_Taxi_Q_Learning.ipynb` from top to bottom.

## Major Files
- `CSCN8020_Assignment2_Taxi_Q_Learning.ipynb` - main notebook
- `assignment2_execution.log` - execution log file
- `assignment2_results_summary.csv` - experiment results table
- `plots/` - generated experiment plots
- `README.md` - repository documentation
- `requirements.txt` - required Python packages
- `.gitignore` - files and folders excluded from Git


