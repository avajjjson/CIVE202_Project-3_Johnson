# CIVE202_Project-3_Johnson
Summary

This project analyzes transportation data from the National Household Travel Survey (NHTS) and the Next Generation Simulation (NGSIM) dataset. The analysis includes three visualizations from NHTS, two time‑series plots from NGSIM, and a full Intelligent Driver Model (IDM) simulation comparing real and simulated follower behavior. All work is completed in a Jupyter notebook using Python.

The project demonstrates skills in data cleaning, visualization, time‑series analysis, and transportation modeling.

User Guide:
Requirements:
Python 3.x
Jupyter Notebook or JupyterLab
Required packages:
- pandas
- numpy
- matplotlib
- seaborn

How to Run:
1. Open CIVE202_code3_Johnson.ipynb in Jupyter Notebook.
2. Run each cell in order using Ctrl+Enter, the Run button, or Run Selected Cell.
3. Ensure NHTS.csv and NGSIM.csv are in the same directory as the notebook.
4. All plots and simulation outputs will appear automatically as the notebook runs.

Inputs Required:
NHTS Dataset (NHTS.csv)
Used for three visualizations:
- Bar chart of vehicle count by fuel type
- Histogram of vehicle age
- Boxplot of vehicle age by make
Required columns:
- fuel_type
- vehicle_age
- make

NGSIM Dataset (NGSIM.csv):
Used for time‑series plots and IDM simulation.
Required columns:
- Time
- leader_acc(m/s^2)
- leader_position(m)
- leader_speed(m/s)
- follower_acc(m/s^2)
- follower_speed(m/s)
- follower_position(m)
- trajectory_number

Outputs Generated:
NHTS Visualizations:
1. Bar Chart — Vehicle Count by Fuel Type
- Uses value_counts() and a Viridis color palette
- Shows distribution of fuel types in the dataset
2. Histogram — Distribution of Vehicle Age
- 20‑bin histogram
- Yellow bars with steel‑blue edges
3. Boxplot — Vehicle Age by Make
- Compares vehicle age across manufacturers
- Rotated x‑axis labels for readability
  
NGSIM Time‑Series Plots
4. Leader Acceleration vs Time
- Line plot using sns.lineplot
5. Leader Position vs Time
- Purple line plot showing roadway movement

IDM Simulation:
The notebook includes a full implementation of the Intelligent Driver Model (IDM):
- Defines the IDM acceleration function
- Extracts a leader–follower trajectory pair
- Simulates follower speed and position over time
Compares:
- Leader (NGSIM)
- Real follower (NGSIM)
- Simulated follower (IDM)

Final output:
- A multi‑line plot showing acceleration vs. time for all three vehicles
- A printed message confirming simulation completion

IDM Parameters Used:
- Desired speed: 30 m/s
- Minimum spacing: 2 m
- Desired time headway: 1.5 s
- Maximum acceleration: 1.0 m/s²
- Comfortable deceleration: 1.5 m/s²
- Acceleration exponent: 4
These values are standard defaults used in transportation modeling.

Notes: 
- All plots use Seaborn’s whitegrid style for clean visualization.
- The simulation uses a time step of 0.1 seconds, matching the NGSIM dataset resolution.
- The simulated follower should closely match the real follower if the IDM parameters are appropriate.
