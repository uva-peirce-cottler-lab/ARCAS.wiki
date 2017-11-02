See README file for user directions


## Experiment Datasets ##
In Vitro: ASCs, Beads, ECs [[download](https://drive.google.com/file/d/0BwUZWtyUnDXYQ2hDa2ZMSC15V0k/view?usp=sharing)]

In Vivo: Live/Dead ASCs Intravitreally Injected into OIR Mice [[download](https://drive.google.com/file/d/0BwUZWtyUnDXYUDdPWTZHRHFfTDA/view?usp=sharing)]


### Simulated Experiments:
_These datasets are generated in real time_
1. SimExp_CellPlacementModel_Comparison.m: Generates a dataset of 2,500 images with a range of values for vessel and cell parameters, and then compares the mean ICF for each image with the Monte Carlo Model of Random Placement, Binomial Model of Random Placement, and Hypergeometric Model of random Placement. Compares output with bland-altman plots, ttests, and multi-variable linear regression.
2. SimExp_StatsComparisonGeneric.m: Generates a simulated experiment with two study groups with a change in vessel and cell density, and then compares results of measuring intercellular colocalization with generic statistics and the CELLCOAV test.
3. SimExp_CircePacking_ImgSize_Driver.m: Calculates circle packing ratio for randomly placed non-overlapping fully contained pixelated circles within images of different sizes. Demonstrates packing ratio changes with image dimension.
4. SimExp_CircePacking_KernelSweep_Driver.m: Calculates circle packing ratio for randomly placed non-overlapping fully contained pixelated circles with a range of circle diameters.
5. SimExp_ImageJoining.m: Validates method of joining data from images in a single biological replicate (combines CDVF, sums colocalizaing cells, sums noncolocalizing cells).
