# Mountain Car with SARSA(λ) and Eligibility Traces

This project implements SARSA(λ) with tile coding for the classic
Mountain Car reinforcement-learning problem.

## Environment Overview

-   State: (position, velocity)
-   Actions: reverse (-1), zero (0), forward (1)
-   Reward: −1 until the goal at position 0.5
-   Episode ends when the goal is reached or the step limit (5000) is
    exceeded.

## Function Approximation

Tile coding is used to approximate action-value functions: - 8 tilings -
2048 max tile indices

## Eligibility Traces

Supported trace types: - Accumulating trace - Dutch trace - Replacing
trace - Replacing trace with clearing

## SARSA(λ)

Each update: 1. ε-greedy action selection 2. Transition and reward
observation 3. TD error computation 4. Trace update 5. Weight update

## Running an Episode

    steps = play(evaluator=sarsa_agent)

## Notes

-   γ = 1.0 (as in Sutton & Barto)
-   Effective α = α / num_tilings
