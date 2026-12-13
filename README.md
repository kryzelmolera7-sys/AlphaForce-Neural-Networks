# AlphaForce-Neural-Networks

---

AlphaForce-Neural-Networks 🧠♟️

Welcome to the official repository for AlphaForce-Neural-Networks, the specialized neural network weights and training data for the Berserker chess engine.

This repository tracks the progression, architecture, and performance of our custom PyTorch-based neural networks as they scale through self-play reinforcement learning.

---

📈 Network Progression & Milestones

Our networks are trained via self-play at a rapid 50ms per move. As the dataset grows, we are seeing exponential jumps in tactical awareness and positional understanding.

The 21K Breakthrough

A massive milestone was recently achieved with the nn-12132026_v100.nn network (21,400 games trained). In a head-to-head match against the older nn.12106052026 (5,047 games) network, the results were staggering:

Metric 21K Network (White) 5K Network (Black)
Accuracy 85.4% 72.9%
Blunders 0 0
Mistakes 1 5
Brilliant Moves 1 0

Highlight: The 21K network played a flawless, zero-blunder game, finding a brilliant Rxa6!! tactic that led to a forced Mate in 6 (M6).

Current Roadmap

☑ 5K Games: Learned basic rules, still making tactical blunders.
☑ 21K Games: Achieved 85%+ accuracy, finding forced mates, and playing clean games.
□ 100K Games (Next Milestone): Scaling data generation to build deeper positional understanding and mitigate diminishing returns.

---

🗂️ Network Naming Conventions

To maintain a clean and organized repository, we use a strict naming convention for our .pt and .nnue weight files.

Standard Hex Format:
Similar to Stockfish's standard, ensuring professional compatibility.

· nn-4f8a9c2e1b3d.nnue
· nn-00c0ffee1234.nnue

Iteration & Checkpoint Format:
Tracks the exact number of self-play games used during training.

· nn-21400games.pt
· nn-50k_progress.pt
· nn-100k_v1.pt

Thematic (Berserker/Norse):

· nn-berserk-8f2a9c.nnue
· nn-valhalla-3d9f2a.nnue
· nn-mjolnir-8e1b5c.nnue

---

⚙️ Training Architecture

· Framework: PyTorch
· Training Method: Pure self-play reinforcement learning
· Move Time: 50ms/move generation
· Hardware/Parallelization: (Add your hardware details here, e.g., Multi-threaded CPU / CUDA GPU)

---

🚀 Usage

To load a network into the Berserker engine, simply drop the .pt or .nnue file into the models/ directory and update the engine's configuration file.

```bash
# Example command to run Berserker with a specific network
./berserker --network models/nn-21400games.pt --threads 4
```

---

📜 License

This project is licensed under the GNU License - see the LICENSE file for details.

🤝 Acknowledgements

· Inspired by the architecture of AlphaZero and Stockfish.
