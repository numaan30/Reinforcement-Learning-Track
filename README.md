 AI Self-Driving Car using NEAT & Pygame

An evolutionary self-driving car simulation built with NEAT (NeuroEvolution of Augmenting Topologies) and Pygame.
The AI learns to drive around a track autonomously using radar sensors and genetic evolution.

Features

  NEAT-based neural network learning
  Radar sensor collision detection
  Lap timing system with fastest lap tracking
  Fitness based on distance travelled
  Real-time Pygame visualization
  Multi-generation evolution

Project Preview

 Track Layout

![Track](learning track.jpeg)

 Car Top View

![Car](AI model.jpeg)

 How It Works

1. Multiple cars spawn on the track.
2. Each car is controlled by a neural network.
3. Cars use 5 radar sensors to detect track boundaries.
4. Based on sensor input, the network decides:

   * Turn left
   * Turn right
   * Slow down
   * Speed up
5. NEAT evolves the population over generations.
6. The best drivers survive and improve.

Neural Network

Inputs: 5 radar distances
Outputs: 4 driving actions
Algorithm: NEAT evolutionary learning
Population Size: 30 

 Project Structure

ai-self-driving-car/
│
├── newcar.py
├── config.txt
├── map.png
├── car.png
├── learning track.jpeg
├── AI model.jpeg
└── README.md

Main simulation logic is implemented in `run_simulation()` which:

* Initializes cars and neural networks
* Updates movement each frame
* Calculates fitness
* Tracks fastest lap time

 Installation

 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/ai-self-driving-car.git
cd ai-self-driving-car
```

2️⃣ Install dependencies

```bash
pip install pygame neat-python
```

 3️⃣ Run the simulation

```bash
python newcar.py
```

 Controls

There are no manual controls — the AI drives automatically.

To exit fullscreen:

```
ALT + F4
```

 Fitness Function

The reward system encourages:

 Longer distance travelled
 Heavy penalty on crash (-100)
 Continuous movement reward

This helps the NEAT algorithm evolve better drivers over generations.

 Lap Timing System

* Lap starts when car crosses start boundary
* Lap ends at finish boundary
* Fastest lap is tracked globally
* Displayed in real time on screen

 Configuration

You can tune the AI in:

```
config.txt
```

Key parameters:

* Population size
* Mutation rates
* Network topology
* Fitness threshold

 Future Improvements

* [ ] Better reward shaping
* [ ] Multiple tracks
* [ ] Save/load best genome
* [ ] Visual sensor toggle
* [ ] Training speed control
* [ ] Reinforcement learning comparison
