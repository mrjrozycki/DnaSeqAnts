# DnaSeqAnts - DNA Sequence Assembly with Ant Colony Optimization

A bioinformatics project that assembles DNA sequences from fragments using Ant Colony Optimization (ACO) algorithm.

## Overview

This project solves the shortest superstring problem for DNA sequencing by:
- Reading DNA fragments from input files
- Computing overlap distances between sequences
- Using Ant Colony Optimization to find the optimal fragment order
- Reconstructing the complete DNA sequence

## Files

- `main.py` - Main script with distance calculations and ACO execution
- `Mrowki.py` - Ant Colony Optimization implementation ("Mrowki" = Polish for "Ants")
- `dane.txt`, `dane2.txt`, `dane3.txt` - Input DNA fragment files
- `testowe.txt` - Test data

## Requirements

- Python 3.x
- NumPy

## Usage

```bash
python main.py
```

The script will:
1. Read DNA sequences from `dane.txt`
2. Compute forward and reverse distance matrices
3. Run ACO algorithm from both start and end directions
4. Output the assembled sequence and its cost

## Algorithm Details

- **Ant Colony Optimization**: Metaheuristic inspired by ant foraging behavior
- **Parameters**: Configurable number of ants, iterations, pheromone evaporation, and weights (alpha, beta)
- **Distance Metric**: Based on sequence overlap (longer overlaps = shorter distances)