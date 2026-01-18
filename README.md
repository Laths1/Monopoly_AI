Monopoly Gymnasium Environment

This repository contains a Gymnasium-compatible reinforcement learning environment for the Monopoly board game. The environment is designed to study economically meaningful decision-making in stochastic, multi-agent settings, with an emphasis on trading, auctions, asset management, and long-term strategic planning.

The primary purpose of this project is to provide a research platform for exploring alternative reinforcement learning paradigms in economically rich domains. Proximal Policy Optimisation (PPO) is included as a sanity check to validate that the environment is technically suitable for reinforcement learning, rather than as a benchmark for algorithmic performance.

------------------------------------------------------------------

Key Features

- Full implementation of the Monopoly board game (South African edition)
- Gymnasium-compatible environment implementing gymnasium.Env
- High-level action abstraction focused on economic decisions
- Dynamic action masking to prevent illegal actions
- Structured observation space capturing board state, player state, and turn context
- Support for trading, auctions, mortgages, and property development
- PPO-based training script for environment validation

------------------------------------------------------------------

Repository Structure

.
|-- monopoly_env
|   |-- monopoly_env.py        Main Gymnasium environment
|   |-- board.py               Board layout and square definitions
|   |-- property.py            Property, Railway, and Utility classes
|   |-- player.py              Player state and asset management
|   |-- trade.py               Trade proposal and resolution logic
|   |-- auction.py             Auction mechanics and bidding heuristics
|   |-- rewards.py             Reward definitions and constants
|   |-- utils.py               Helper functions and normalisation utilities
|   |-- __init__.py
|
|-- training
|   |-- train_ppo.py            PPO training script
|   |-- evaluate.py             Optional evaluation or rollout script
|   |-- callbacks.py            Logging and diagnostics
|
|-- configs
|   |-- ppo_config.yaml         PPO hyperparameters
|
|-- requirements.txt
|-- README.txt
|-- LICENSE

Note: File names may vary slightly depending on refactoring, but the logical structure remains consistent.

------------------------------------------------------------------

Environment Overview

Observation Space

Each observation is a fixed-length continuous vector composed of four components:

s_t = [ board_state | player_state | turn_context | action_mask ]

Board state encodes ownership, mortgage status, and prices for all properties, railways, and utilities.

Player state includes cash balance, board position, jail status, and a detailed asset portfolio.

Turn context captures recent dice rolls and positional changes.

The action mask indicates which actions are legally available in the current state.

All features are normalised for numerical stability.

------------------------------------------------------------------

Action Space

The environment uses a discrete action space with the following high-level actions:

0  Buy asset
1  Initiate trade
2  Start auction
3  Build house
4  Build hotel
5  Sell house
6  Sell hotel
7  Mortgage asset
8  Unmortgage asset
9  Pay to leave jail
10 Stay in jail

Low-level stochastic actions such as dice rolling are handled internally by the environment.

------------------------------------------------------------------

Installation

1. Clone the repository

git clone https://github.com/yourusername/monopoly-gymnasium.git
cd monopoly-gymnasium

2. Create and activate a virtual environment (recommended)

python -m venv venv
source venv/bin/activate    (Linux or macOS)
venv\Scripts\activate       (Windows)

3. Install dependencies

Key dependencies include gymnasium, stable-baselines3, numpy, and torch.

------------------------------------------------------------------

Running PPO Training

run run.py

------------------------------------------------------------------

Expected Behaviour

- Learning is slow and unstable
- High variance in episode returns is expected
- Poor performance does not imply environment errors
- PPO convergence is not guaranteed

These characteristics are typical of environments with sparse rewards, delayed credit assignment, and complex multi-agent interactions.

------------------------------------------------------------------

Limitations

- Computationally expensive episodes
- Auction and trade resolution relies on heuristics
- Multi-agent learning is approximated using environment-controlled opponents
- PPO is not expected to achieve strong performance

------------------------------------------------------------------

Research Use Case

This environment is intended for academic and experimental research, including:

- Economic decision-making in reinforcement learning
- Action abstraction strategies
- Sequence-based and transformer architectures
- Learning under delayed and sparse rewards
- Strategic reasoning in multi-agent settings

It is not intended as a competitive benchmark.

------------------------------------------------------------------

Future Work

- Multi-agent self-play training
- Transformer-based state representations
- Explicit opponent modelling
- Curriculum learning and reward shaping
- Comparative studies across economic games


