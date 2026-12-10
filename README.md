# Comparison between Simulated annealing and Genetic Algorithm for finding a short tour through 50 cities

In this project I've compared Simulated Annealing (SA) and Genetic Algorithm (GA) on a map of 50 cities. It's a classic TSP (travelling salesman problem) where you have to visit each of the selected cities once and return to your starting point. The objective is to minimise the total straight line distance travelled.SA changes one route at a time and is able to take a longer route during its search. GA maintains a population of routes and creates new routes by recombining parts of two parent routes.

## Run the project in Google Colab

1. In Google Drive, please create a folder called `Datasets` under **My Drive**. Upload the dataset as `cities 2 (1).csv`.
2. Open [Google Colab](https://colab.research.google.com/) and upload the code in [AIFSO\_Final\_Code.ipynb](AIFSO_Final_Code.ipynb).

Select **Runtime → Run all** and approve the Google Drive connection when it asks for. The notebook reads the CSV from `/content/drive/MyDrive/Datasets/cities 2 (1).csv`. The notebook uses Python 3, NumPy, pandas, SciPy and Matplotlib.

## Experiment

The notebook tests 16 parameter settings for each algorithm using pilot seeds 101–103 on the 20 and 50 city maps. It then goes on to compare the selected settings on the 10, 20, 30, 40 and 50 city maps. Seed 72 is used to fix the city subsets. Each algorithm is given 6,000 route evaluations per run and uses the same 30 test seeds (1001-1030) which gives 300 final runs.

Plots are produced after each stage. They look at route length, variation across the runs, convergence and runtime. A paired sign test is used to determine how often each algorithm finds the shorter route for a given seed.

## Results and outputs

|50-city result|Simulated annealing|Genetic algorithm|
|-|-:|-:|
|Mean distance across 30 runs|611.47|627.84|
|Shortest distance found|559.86|582.74|

SA found the 50 city route in 20 of the 30 paired runs. On the 30 city map it was GA that got closer to the nearest neighbour reference distance (27 of 30 for GA, 23 of 30 for SA).

