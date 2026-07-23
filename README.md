# RL Resource Allocation Environment

This project is a reinforcement-learning-inspired environment for resource allocation across services. It simulates traffic and resource usage so that agents can learn to balance load under latency and throughput constraints, with clear evaluation metrics.

## Problem It Solves

In large systems, it is hard to decide how to distribute load and resources across services while keeping latency low and throughput high. This environment provides a controlled sandbox where we can test different allocation strategies and policies and measure their impact on performance.

## Tech Stack

- Python3 for environment implementation and agent interaction
- Configuration-driven scenarios to model different traffic patterns
- Metrics and reward functions focused on latency, throughput, and resource utilization

## Key Features

- Multiple service nodes with configurable capacities and traffic profiles
- Reward functions based on meeting latency and throughput targets
- Evaluation logic for comparing different allocation strategies and policies
