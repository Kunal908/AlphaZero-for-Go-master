# AlphaZero for Go

This is an implementation of the AlphaZero algorithm applied to the game of Go. AlphaZero is a reinforcement learning algorithm that uses self-play and Monte Carlo Tree Search (MCTS) combined with a neural network to learn optimal strategies for board games.

## Features

- **Self-Play Training**: The algorithm improves by playing games against itself.
- **Monte Carlo Tree Search (MCTS)**: Used for move selection during gameplay and training.
- **Neural Network**: A policy-value network that predicts move probabilities and game outcomes.
- **Match Simulation**: Play matches between different AI players.
- **Tournament Mode**: Run tournaments between multiple players.
- **Pre-trained Models**: Download and use pre-trained models.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Kunal908/AlphaZero-for-Go.git
   cd AlphaZero-for-Go
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

   Note: This project requires both PyTorch and TensorFlow. Make sure you have compatible versions installed.

3. (Optional) Download a pre-trained model:
   ```bash
   chmod +x download_model_6.sh
   ./download_model_6.sh
   ```

## Usage

### Training

To train the model, run the self-play script:
```bash
./train.sh
```
This will start the self-play process, generating training data and improving the neural network.

### Playing a Single Match

To play a single match between two players, modify `single_match.py` to import the desired players and run:
```bash
python3 single_match.py
```

The available players are:
- `AlphaGoPlayer_1.py`: Random player
- `AlphaGoPlayer_2.py`: Another variant
- `AlphaGoPlayer_6.py`: Trained AlphaZero player (requires model)

### Running a Tournament

To run a tournament between multiple players:
```bash
python3 tournament.py
```
Modify the `student_list` in `tournament.py` to include the players you want to compete.

## Project Structure

- `AlphaGoPlayer_*.py`: Different AI player implementations
- `goSim.py`: Go game simulation environment using OpenAI Gym and Pachi
- `single_match.py`: Script to run a single match between two players
- `tournament.py`: Script to run tournaments between multiple players
- `train.sh`: Training script
- `download_model_6.sh`: Script to download pre-trained model
- `utils_6/`: Utility modules
  - `config.py`: Configuration parameters
  - `MCTS.py`: Monte Carlo Tree Search implementation
  - `policyValueNet.py`: Neural network architecture
  - `selfPlay.py`: Self-play training logic
  - `utils.py`: Helper functions
- `model_6/`: Directory for saved models
- `requirements.txt`: Python dependencies

## Configuration

Key parameters can be adjusted in `utils_6/config.py`:
- `BOARD_SIZE`: Size of the Go board (default: 13)
- `NUM_SIMULATIONS`: Number of MCTS simulations per move
- `NUM_EPISODES`: Number of self-play episodes for training
- And more...

## Dependencies

- PyTorch: For neural network training
- TensorFlow: For tensorboard logging
- NumPy: Numerical computations
- SciPy: Scientific computing
- Gym: Reinforcement learning environment
- Pachi-py: Go game engine
- And others (see `requirements.txt`)

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues.
