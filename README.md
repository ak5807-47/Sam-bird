SAM  Bird AI: NeuroEvolution of Augmenting Topologies (NEAT)
This project demonstrates the power of Genetic Algorithms and Neural Networks by training an AI to master the game Flappy Bird. Using the NEAT-Python library and Pygame, the AI evolves from a state of total randomness to near-perfect performance through a process of simulated natural selection.

🚀 How it Works
Unlike traditional AI that follows a fixed set of "if-then" rules, this agent uses NeuroEvolution. It starts with a population of birds with random neural networks and evolves them over several generations.

1. The Inputs (Sensory Data)
Each bird "sees" the game through three specific data points provided to its neural network every frame:

Bird's Y-Position: Its current height on the screen.

Distance to Top Pipe: Vertical distance to the top pipe of the upcoming gap.

Distance to Bottom Pipe: Vertical distance to the bottom pipe of the upcoming gap.

2. The Decision (Output)
The neural network processes the inputs and produces a value between 0 and 1.

If Output > 0.5: The bird triggers the jump() function.

Otherwise: The bird continues to fall due to gravity.

3. Fitness Function (Reward System)
The AI learns by maximizing its Fitness Score. Birds are rewarded and penalized based on their behavior:

Survival: +0.1 fitness points for every frame they stay alive.

Success: +5.0 fitness points for successfully passing through a pipe gap.

Failure: -1.0 fitness penalty for colliding with a pipe or the ground.

🧬 The Evolutionary Process
Generation 0: A population (e.g., 50 birds) is initialized with random weights and connections.

Evaluation: All birds play the game simultaneously.

Selection: The birds with the highest fitness are selected as "parents" for the next generation.

Crossover & Mutation: NEAT creates a new population by mixing the genes of parents and applying random mutations (adding new neurons, changing weights, or enabling/disabling connections).

Iteration: This cycle repeats until a bird reaches the fitness_threshold defined in the configuration.

🛠️ Installation & Setup
Prerequisites
Python 3.7 or higher

Pip (Python package manager)

1. Clone the Repository
Bash
git clone https://github.com/yourusername/flappy-bird-ai.git
cd flappy-bird-ai
2. Install Dependencies
Bash
pip install pygame neat-python
3. Project Structure
Ensure your directory is organized as follows:

Plaintext
├── bird.py            # Main game logic and NEAT implementation
├── config.txt         # NEAT algorithm parameters
└── imgs/              # Sprite assets (bird, pipe, bg, base)
4. Run the Simulation
Bash
python bird.py
⚙️ Configuration
The config.txt file allows you to tweak the "laws of evolution." Key parameters include:

pop_size: Number of birds per generation.

fitness_threshold: The score at which the AI is considered "perfect."

activation_mutate_rate: Probability of a neuron changing its activation function.

🏆 Results
By Generation 5–10, the birds typically learn to stay within the pipe boundaries. By Generation 20+, the birds usually achieve "perfect" play, capable of flying through pipes indefinitely.
!
