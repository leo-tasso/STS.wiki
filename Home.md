
## Table of Contents
1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [Solution Paradigms](#solution-paradigms)
4. [Project Architecture](#project-architecture)
5. [Features & Capabilities](#features--capabilities)
6. [Usage Examples](#usage-examples)
7. [Result Analysis](#result-analysis)
8. [Advanced Features](#advanced-features)
9. [Performance Optimization](#performance-optimization)
10. [Docker Environment](#docker-environment)
11. [Experimental Features](#experimental-features)
12. [Result Validation](#result-validation)

---

## Overview

The Sports Tournament Scheduling (STS) platform is a comprehensive multi-paradigm optimization framework for solving complex sports tournament scheduling problems. It implements **four distinct optimization approaches**:

- **Constraint Programming (CP)** using MiniZinc
- **Mixed Integer Programming (MIP)** using PuLP
- **Boolean Satisfiability (SAT)** using Z3
- **Satisfiability Modulo Theories (SMT)** using Z3

### Problem Definition
The system solves the **Single Round Robin Tournament Scheduling Problem** where:
- `n` teams (even number) play each other exactly once
- Games are organized in `n-1` weeks with `n/2` periods per week
- Each team plays exactly once per week
- Minimize home/away imbalances (for optimization variants)

---

## Installation & Setup

### Prerequisites
- **Python 3.8+** with pip
- **MiniZinc** (for CP models): Download from https://www.minizinc.org/
- **Docker** (optional, for containerized execution)

### Quick Installation
```bash
# Clone the repository
git clone <repository-url>
cd STS

# Install Python dependencies
pip install -r requirements.txt

# Verify installation
python test/run_all_models.py -n 6
```

### Dependencies Overview
- **z3-solver**: SAT/SMT solving capabilities
- **python-sat**: Additional SAT solver implementations
- **matplotlib**: Visualization and plotting
- **pulp**: Mixed Integer Programming interface
- **Standard library**: os, json, argparse, statistics, concurrent.futures

---

## Solution Paradigms

### Constraint Programming (CP)
- **Solver**: MiniZinc with Chuffed/Gecode backends
- **Best For**: Medium to large instances (8-16 teams)
- **Optimization**: Minimizes home/away imbalances
- **Features**: Advanced symmetry breaking, implied constraints

#### CP Model Variants
- **sts.mzn**: Optimized version with full constraint set
- **stsNoOpt.mzn**: Basic version without optimization
- **Experimental models**: Advanced constraint combinations

### Mixed Integer Programming (MIP)
- **Solver**: PuLP with CBC/Gurobi/CPLEX backends
- **Best For**: Small to medium instances (4-12 teams)
- **Optimization**: Proven optimal solutions
- **Features**: Commercial solver support, branch-and-bound

### Boolean Satisfiability (SAT)
- **Solver**: Z3 with multiple encoding strategies
- **Best For**: Small instances (4-10 teams)
- **Approach**: Decision problem (satisfiable/unsatisfiable)
- **Features**: Multiple encoding techniques, clause learning

#### SAT Encoding Strategies
- **Direct encoding**: Boolean variables for each possible assignment
- **Order encoding**: Sequential assignments with ordering constraints
- **At-most-one constraints**: Efficient cardinality constraints

### Satisfiability Modulo Theories (SMT)
- **Solver**: Z3 with integer arithmetic
- **Best For**: Small to medium instances (4-12 teams)
- **Approach**: First-order logic with arithmetic
- **Features**: Natural problem modeling, efficient constraint handling

---

## Project Architecture

```
STS/
├── source/               # Core solver implementations
│   ├── CP/              # MiniZinc constraint programming
│   │   ├── sts.mzn      # Main optimized CP model
│   │   ├── stsNoOpt.mzn # Basic CP model
│   │   └── *.dzn        # Data files and configurations
│   ├── MIP/             # Mixed Integer Programming
│   │   └── sts.py       # PuLP-based MIP solver
│   ├── SAT/             # Boolean Satisfiability
│   │   ├── sts.py       # Main SAT solver
│   │   └── sat_encodings.py # Encoding strategies
│   └── SMT/             # Satisfiability Modulo Theories
│       └── sts.py       # Z3-based SMT solver
├── test/                # Testing and execution scripts
│   ├── run_all_models.py    # Cross-paradigm runner
│   ├── solution_checker.py # Solution validation
│   ├── CP/run_CP.py         # CP-specific runner
│   ├── MIP/run_MIP.py       # MIP-specific runner
│   ├── SAT/run_SAT.py       # SAT-specific runner
│   └── SMT/run_SMT.py       # SMT-specific runner
├── res/                 # Results and archives
│   ├── archive/         # Historical benchmark results
│   ├── CP/             # CP-specific results
│   ├── MIP/            # MIP-specific results
│   ├── SAT/            # SAT-specific results
│   └── SMT/            # SMT-specific results
├── experimental/        # Advanced features and research
│   └── CP/             # Experimental CP models
├── report/             # Documentation and analysis
└── docker-compose.yml  # Container orchestration
```

---

## Features & Capabilities

### Core Features
- **Multi-paradigm solving**: Four different optimization approaches
- **Statistical reliability**: Multi-run averaging with confidence intervals
- **Parallel execution**: Concurrent solver execution for performance
- **Cross-paradigm comparison**: Unified interface for all solvers
- **Solution validation**: Comprehensive constraint verification
- **Result archiving**: Structured storage of benchmark results

### Constraint Management
- **Symmetry breaking**: Week/period/team ordering constraints
- **Implied constraints**: Derived constraints for performance
- **Modular design**: Configurable constraint combinations
- **Experimental variants**: Advanced constraint research

### Optimization Features
- **Multi-objective**: Primary feasibility + secondary optimization
- **Home/away balancing**: Minimize venue assignment imbalances
- **Optimal solutions**: Proven optimality for smaller instances
- **Heuristic guidance**: Search strategies and variable ordering

---

## Usage Examples

### Single Model Execution
```bash
# Constraint Programming (6 teams)
python test/CP/run_CP.py -n 6

# Mixed Integer Programming (8 teams)
python test/MIP/run_MIP.py -n 8

# SAT Solver (4 teams)
python test/SAT/run_SAT.py 4

# SMT Solver (10 teams)
python test/SMT/run_SMT.py 10
```

### Cross-Paradigm Comparison
```bash
# Run all solvers with 6 teams
python test/run_all_models.py -n 6

# Run with timeout and verbose output
python test/run_all_models.py -n 8 --timeout 600 --verbose

# Parallel execution mode
python test/run_all_models.py -n 10 --parallel
```

### Advanced Configuration
```bash
# CP with specific constraints
python test/CP/run_CP.py -n 8 --constraints use_symm_break_weeks,use_implied_matches_per_team

# MIP with commercial solver
python test/MIP/run_MIP.py -n 6 --solver GUROBI

# Multiple runs for statistics
python test/run_all_models.py -n 6 --runs 10
```

---

## Result Analysis

### Output Format
All solvers produce standardized JSON output:

```json
{
  "model_name": {
    "time": 3.14,           // Execution time (seconds)
    "optimal": true,        // Optimality status
    "obj": 1,              // Objective value
    "sol": [...],          // Schedule matrix
    "solver": "chuffed",   // Solver used
    "constraints": [...],   // Active constraints
    "runs_info": {         // Statistical summary
      "total_runs": 5,
      "successful_runs": 5,
      "time_stats": {...},
      "obj_stats": {...}
    }
  }
}
```

### Schedule Representation
- **3D Matrix**: `[periods][weeks][match_pairs]`
- **Team encoding**: Integer team identifiers (1 to n)
- **Match format**: `[home_team, away_team]` pairs

### Performance Metrics
- **Execution time**: Wall-clock solving time
- **Optimality**: Whether solution is proven optimal
- **Objective value**: Home/away imbalance measure
- **Success rate**: Fraction of successful runs

---

## Advanced Features

### Plotting and Visualization
```bash
# Generate performance plots
python test/CP/plot_results.py

# Custom visualization parameters
python test/CP/plot_results.py --results-dir custom_results --output plots/
```

### Solution Validation
```bash
# Validate specific solution file
python test/solution_checker.py results/solution.json

# Batch validation
python test/solution_checker_no_recursion.py results/
```

### Benchmarking Suite
- **Automated testing**: Systematic performance evaluation
- **Statistical analysis**: Mean, median, standard deviation
- **Comparison tools**: Cross-solver performance analysis
- **Archive management**: Historical result tracking

---

## Performance Optimization

### CP Optimization Strategies
- **Search heuristics**: Variable and value ordering
- **Restart strategies**: Luby sequence restart policies
- **Relaxation techniques**: Relax-and-reconstruct methods
- **Constraint propagation**: Implied constraint generation

### MIP Solver Configuration
- **Commercial solvers**: Gurobi, CPLEX integration
- **Preprocessing**: Problem size reduction
- **Cutting planes**: Advanced MIP techniques
- **Parallel solving**: Multi-threaded execution

### SAT Encoding Optimization
- **Multiple encodings**: Direct, order, cardinality-based
- **Clause minimization**: Redundancy elimination
- **Unit propagation**: Efficient constraint propagation
- **Conflict-driven learning**: Advanced SAT techniques

---

## Docker Environment

### Container Setup
```bash
# Build container
docker-compose build

# Run interactive session
docker-compose run --rm sts

# Execute specific command
docker-compose run --rm sts python test/run_all_models.py -n 6
```

### Container Features
- **Ubuntu 22.04** base with all dependencies
- **MiniZinc installation** with CP solvers
- **Python environment** with required packages
- **Volume mounting** for result persistence
- **Interactive mode** for development

---

## Experimental Features

### Advanced CP Models
Located in `experimental/CP/`:
- **matches.mzn**: Alternative match-based formulation
- **stsDualV.mzn**: Dual variable approach
- **Enhanced symmetry breaking**: Research-level constraints

### Configuration Options
- **Modular constraints**: Enable/disable specific constraint groups
- **Solver parameterization**: Fine-tune solver settings
- **Search strategies**: Experimental search heuristics
- **Problem variants**: Extended problem formulations

---

## Result Validation

### Automatic Verification
The solution checker validates:
- **Constraint satisfaction**: All tournament rules
- **Schedule completeness**: Every team plays every other team
- **Timing constraints**: One game per team per week
- **Format compliance**: Correct data structure

### Error Detection
- **Fatal errors**: Invalid solutions, timeouts
- **Constraint violations**: Rule breaking
- **Format issues**: Malformed output
- **Statistical anomalies**: Unexpected performance

### Usage
```bash
# Check single solution
python test/solution_checker.py solution.json

# Batch validation with detailed output
python test/solution_checker_no_recursion.py results/ --verbose
```

---
