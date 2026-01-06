# Trace Based Reinforcement in a Tiny Graph Maze

This repository is a beginner friendly demonstration of how a simple agent can learn to prefer good decisions over bad ones in a small directed maze. The maze is represented as a graph, where each node is a state and each outgoing arrow is a possible action. The agent stores a probability distribution over the outgoing edges at each state, starts with uniform probabilities, and then updates those probabilities based on the outcome of each episode.

The core idea is trace based credit assignment. When an episode ends, we do not only “reward or punish the last move.” Instead, we keep an eligibility trace that remembers which recent actions were taken, with older actions fading over time. The final episode signal is then applied to all traced actions so that the whole sequence is reinforced or weakened in a smooth way.

The notebook also includes an enhanced visualization so you can literally see probabilities shifting on the graph. Edges with higher probability become greener and thicker. Edges on the episode path can be highlighted in blue. When updates are applied, probability changes can be shown next to the edge probabilities.

## What you will see when you run it

You start with a maze where every choice is equally likely.

You run a random walk to see what happens when the agent has no learning.

You run a successful episode and apply positive reinforcement so the edges on that route become more likely.

You run a failed episode and apply a negative update so the edges on that bad route become less likely.

You train for many episodes and plot a moving average learning curve for success rate.

You extract a greedy path at the end to show the most likely route implied by the learned policy.

## Repository layout

This project is easiest to use as a single Jupyter Notebook so you can read explanations and run cells one by one.

A typical structure is:

- `snarc_trace_maze.ipynb`  
  The notebook version of the code with beginner friendly markdown explanations between code cells.

You may also keep an optional pure Python script if you want to run it without Jupyter:

- `snarc_trace_maze.py`

## Requirements

Python 3.9 or newer works well.

The only external dependency is Matplotlib. NumPy is imported and is commonly available in most Python setups, especially if you are using Anaconda or Colab.

Install dependencies with:

```bash
pip install matplotlib numpy
