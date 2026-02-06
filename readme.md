# Hangman AI Agent - ML Hackathon

## Project Overview
An intelligent Hangman-solving agent that combines **Hidden Markov Models (HMM)** with **Reinforcement Learning (RL)** to play Hangman optimally. The system learns patterns from a 50,000-word corpus to make strategic letter guesses with minimal mistakes.

## Challenge Description
Build a hybrid AI system that doesn't just win at Hangman, but wins efficiently by:
- Making informed, probabilistic predictions about hidden letters
- Learning optimal decision-making strategies through reinforcement learning
- Minimizing wrong guesses and maximizing success rate

## System Architecture

### Part 1: Hidden Markov Model (HMM)
The **probabilistic oracle** that estimates letter probabilities:
- **Training Data**: 50,000-word English corpus (`corpus.txt`)
- **Purpose**: Predict probability distribution over alphabet for each blank position
- **Output**: Probability estimates for remaining letters given current game state

**Key Design Decisions:**
- Hidden states representation
- Emission probabilities structure
- Pattern learning from word corpus

### Part 2: Reinforcement Learning Agent
The **decision-making brain** that selects optimal guesses:

**RL Components:**
- **State**: Current masked word, guessed letters, remaining lives, HMM probability distribution
- **Actions**: Guess any unguessed letter from alphabet
- **Reward Function**: Designed to:
  - maximize game wins
  - inimize wrong guesses (life loss)
  - Avoid inefficient/repeated guesses

**Environment**: Custom Hangman game simulator for agent training

## Dataset

-   **Training**: `corpus.txt` - 50,000 English words
-   **Testing**: `test.txt` - 2,000 words for evaluation
-   **Constraint**: No external word lists or pre-trained models allowed

## Implementation Highlights

### HMM Implementation
- Learns letter patterns and positional dependencies from corpus
- Provides probability distributions for strategic guessing
- Context-aware predictions based on partial word knowledge

### RL Agent
- Custom Hangman environment with episodic gameplay
- State representation incorporating HMM insights
- Reward shaping for optimal play strategy
- Policy learning through trial and error



