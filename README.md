# MZ self aligning torque tire simulation
Simulate the self aligning force values of the tires based on pacejak tire coefficients. Coefficients are found via optimizing the coefficients based on tire test data using least squared optimization.

Two tires are used by the club: LC0 and R20 Hoosier tires, R20 is the focus for this simulation.

# Submodules
After updating this repository's main branch, you must update the simulations that use this as a submodule (Simulation-Common, Simulation-EV, Simulation-IC). To do so, follow the instructions below:

When cloning the repository for the first time, clone the repository, and set up the submodules.
```
git submodule update --init --recursive
```

To update this repository with the newest version of the submodule, run the command 
```
git submodule update --remote <path/to/submodule>
```

To update the repository with a specific version of the submodule, update hash of the submodule in this repository to the hash for the specific commit
```
cd path/to/submodule
git fetch
git checkout <commit-hash>
```

# Architecture
![Current architecture diagram](current.drawio.svg)

Note: changing the run file (input for generator.m) changes what data to look at, and depending on the run what tire to look at

If the run file is changed or tire being simulated is changed, change the other file/folder names in the matlab scripts so it matches and doesn't overwrite other data.

grapher.m: graph self aligning torque and slip angle

generatorIA0.m: parse data and filter by nominal load and inclination angle 0

generatorIA2.m: parse data and filter by nominal load and inclination angle 2

generatorIA4.m: parse data and filter by nominal load and inclination angle 4

organize.m: filters the data more by binding certain values

combiner.m: combine all the filtered data to a few files for input into optimizer

R20MZ_optimizer.m: using least squared optimization, optimize the RMSE (Root Mean Squared Error value) for a R20 tire

pacejkaMZ.m: function that determines the self aligning torque value using tire coefficients

