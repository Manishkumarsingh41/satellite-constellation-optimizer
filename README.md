# Satellite Constellation Optimizer

Design a low Earth orbit satellite constellation that gives maximum ground coverage with the minimum number of satellites, and search for the best design with a genetic algorithm.

By Manish Kumar Singh. This project pairs orbital mechanics simulation with evolutionary optimization, and the planned reinforcement learning extension connects it to the Autonomous Rocket Landing AI project, where PPO and SAC agents already land a rocket in simulation.

## What it does

1. Simulates circular orbits for a Walker style constellation, multiple orbital planes with evenly spaced satellites.
2. Measures coverage over a latitude and longitude ground grid across time, using a 10 degree minimum elevation angle and latitude weighting.
3. Visualizes satellite ground tracks and the coverage map.
4. Runs a genetic algorithm over altitude, inclination, number of planes and satellites per plane. Fitness rewards coverage and penalizes satellite count.
5. Prints a results table comparing the starting design with the optimized design.

Only numpy and matplotlib are used.

## Kaggle result

Live notebook: https://www.kaggle.com/code/msrajputt4102/satellite-constellation-optimizer

Full run on Kaggle, population 24 and 25 generations: baseline design 60 satellites gave 72 percent coverage, optimized design gave 99.96 percent coverage with only 49 satellites.

## First local test result

Small scale test run, population 12 and 6 generations:

| Design | Altitude km | Inclination | Planes | Sats per plane | Total sats | Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | 550 | 53.0 | 6 | 10 | 60 | 72.00 % |
| Optimized GA | 1042 | 98.0 | 5 | 11 | 55 | 99.43 % |

The full notebook runs population 24 and 25 generations, which takes well under a minute.

## How to run on Kaggle

1. Log in to Kaggle and create a new notebook.
2. Upload `satellite_constellation_optimizer.ipynb` through File, Import Notebook.
3. In the notebook settings, set Accelerator to GPU T4 x2. This first version is vectorized numpy on CPU, so the GPU is not required yet, but attaching it now keeps the setup ready for the reinforcement learning version.
4. Run all cells. The baseline coverage, ground track plot, coverage map, genetic algorithm progress, convergence plot and final results table appear in order.
5. Save the version with outputs, then make the notebook public so it works as portfolio proof.

## Roadmap

1. Add Earth rotation so ground tracks drift realistically over a full day.
2. Score worst case coverage and maximum revisit gap, not only the average.
3. Replace the genetic algorithm with reinforcement learning, PPO and SAC, and compare both optimizers on the same simulator. This is where the Kaggle T4 x2 GPU gets used.
4. Add a cost model per satellite and per launch, then optimize coverage per unit cost.
5. Build a Streamlit dashboard so anyone can move sliders and see coverage change live.

## Files

- `satellite_constellation_optimizer.ipynb` is the Kaggle notebook, version 1.
- `build/` holds the local notebook generator and the small scale test script used to verify the notebook before upload.
