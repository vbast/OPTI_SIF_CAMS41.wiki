For the run example, please, download the following input NETCDF-files:

* [GOSAT_SIF_2010_2013.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/GOSAT_SIF_2010_2013.nc)
* [JUNG_GPP_2010_2013.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/JUNG_GPP_2010_2013.nc)
* [CTESSEL_GPP_2010_2013.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/CTESSEL_GPP_2010_2013.nc)
* [CTESSEL_CVH.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/CTESSEL_CVH.nc)
* [CTESSEL_CVL.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/CTESSEL_CVL.nc)
* [CTESSEL_TVH.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/CTESSEL_TVH.nc)
* [CTESSEL_TVL.nc](http://dods.lsce.ipsl.fr/mosaic/CAMS41/CTESSEL_TVL.nc)

or all these files in one package: [demo_cams41.zip](http://dods.lsce.ipsl.fr/mosaic/CAMS41/demo_cams41.zip).

For the script demonstration we use the SIF observations from GOSAT product, the GPP estimates from MTE product (M.Jung et al., 2011) and the GPP simulations from CTESSEL model. All data streams are set at 0.5° resolution and cover 4 years (2010-2013 at monthly frequency). SIF data have the units of mW/(sr·nm·m<sup>2</sup>), GPP data have the units of kgC/(year·m<sup>2</sup>). Given this, the ranges of variation for the optimized parameters are set to [0.05, 1.0] for the slope parameter (<img src="https://latex.codecogs.com/svg.latex?a"/>) and [-1.5, 2.5] for the intercept parameter (<img src="https://latex.codecogs.com/svg.latex?b"/>) with an error of 40% of the variation ranges. Additionally to these data streams the data on vegetation cover fractions and types for low and high vegetation are provided to the script.

Create the configuration file "run.def" in a text-format with the following content:
```
sif_path = GOSAT_SIF_2010_2013.nc
sif_var = sif
sif_lat = lat
sif_lon = lon
sif_area = area

obs_path = JUNG_GPP_2010_2013.nc
obs_var = gpp

sim_path = CTESSEL_GPP_2010_2013.nc
sim_var = gpp

cvh_path = CTESSEL_CVH.nc
cvh_var  = cvh
cvl_path = CTESSEL_CVL.nc
cvl_var  = cvl
tvh_path = CTESSEL_TVH.nc
tvh_var  = TVH
tvl_path = CTESSEL_TVL.nc
tvl_var  = TVL

veg_threshold = 0.6

a_prior = 0.25
a_min   = 0.05
a_max   = 1
a_error = 40%

b_prior = 0.25
b_min   = -1.5
b_max   = 2.5
b_error = 40%

opt_method = bfgs

ok_plot = y
ok_smooth = n
ok_zonal = n
ok_seasonal = n
```
To launch the script run the command:
```
python opti_sif_cams41.py run.def
```
The script first reads the data and prints some descriptive information:
```
SIF data loaded : shape (48, 360, 720), range [-3.24, 2.04], 248236 data points
OBS data loaded : shape (48, 360, 720), range [-0.2, 4.77], 3107280 data points
SIM data loaded : shape (48, 360, 720), range [-4.56e-16, 5.02], 12441600 data points
CVH data loaded : shape (360, 720), range [0, 1], 259200 data points
CVL data loaded : shape (360, 720), range [0, 1], 259200 data points
TVH data loaded : shape (360, 720), range [0, 19], 259200 data points
TVL data loaded : shape (360, 720), range [0, 17], 259200 data points
ntime : 48 (number of time steps)
nobs  : 197338 (number of synchronous SIF & OBS & SIM data points across all time steps)
nveg  : 60763 (number of points with vegetation cover)
```
Then it defines the PFT list based on the vegetation types/fractions data and the run configuration:
```
PFT list (15):
   01 : 5666 points, 9.3% (Crops, mixed farming)
   02 : 4791 points, 7.9% (Short grass)
   03 : 3958 points, 6.5% (Evergreen needleleaf)
   04 : 1954 points, 3.2% (Deciduous needleleaf)
   05 : 2458 points, 4% (Deciduous broadleaf)
   06 : 5054 points, 8.3% (Evergreen broadleaf)
   07 : 3049 points, 5% (Tall grass)
   09 : 8265 points, 14% (Tundra)
   10 : 1261 points, 2.1% (Irrigated crops)
   11 : 8624 points, 14% (Semidesert)
   13 : 823 points, 1.4% (Bogs and marshes)
   16 : 302 points, 0.5% (Evergreen shrubs)
   17 : 1568 points, 2.6% (Deciduous shrubs)
   18 : 2027 points, 3.3% (Mixed forest - Wood)
   19 : 6175 points, 10% (Interrupted forest)
   Non-attributed vegetation points : 4788, 7.9%
```
Also it prints data for the optimized parameters:
```
Optimized parameters data :
   a_prior = 0.25
   a_min = 0.05
   a_max = 1.0
   a_error = 0.38
   b_prior = 0.25
   b_min = -1.5
   b_max = 2.5
   b_error = 1.6
```
And performs the optimization individually for each PFT. For example, for the PFT5 the script succeeds to converge and find the optimal parameter set in 5 steps. The evolution of the cost-function value and the corresponding parameters are printed at each iteration:
```
Optimization for PFT05, alldata
   nobs : 9712
   RMSD_prior : 0.464
   RUN L-BFGS-B OPTIMIZATION
   a = 0.25	b = 0.25	cost = 9712.0
   a = 0.05	b = -1.5	cost = 116556.955093
   a = 0.209	b = -0.11	cost = 2057.67008489
   a = 0.174	b = -0.0622	cost = 1724.62545317
   a = 0.112	b = 0.0206	cost = 1497.92712313
   a_post : 0.112, b_post : 0.0206
   RMSD_post : 0.182
   RMSD reduction : 61%
```
In the end of each optimization cycle the set of plots is created, including:

![sif_sat_05](https://user-images.githubusercontent.com/43853468/49333237-6b23d500-f5bb-11e8-93ea-7146a183d583.png)

Fig. 1. Map for the SIF satellite data.

![sif_sim_05](https://user-images.githubusercontent.com/43853468/49333239-6bbc6b80-f5bb-11e8-871c-2a4a41be2491.png)

Fig. 2. Map for the SIF simulation data.

![sif_ts_05](https://user-images.githubusercontent.com/43853468/49333240-6bbc6b80-f5bb-11e8-9d40-3d700e0ad09a.png)

Fig. 3. Time-series for the global mean SIF data.

![gpp_ts_05](https://user-images.githubusercontent.com/43853468/49333236-6b23d500-f5bb-11e8-9782-672b3ab598fb.png)

Fig. 4. Time-series for the global mean GPP data.

![dgpp_ts_05](https://user-images.githubusercontent.com/43853468/49333235-6b23d500-f5bb-11e8-8608-5f2caff142be.png)

Fig. 5. Time-series for the global mean Delta-GPP data.

![sif_scat_05](https://user-images.githubusercontent.com/43853468/49333238-6bbc6b80-f5bb-11e8-8d30-1e3669c3c7d3.png)

Fig. 6. Scatter plot for SIF data.

![dgpp_scat_05](https://user-images.githubusercontent.com/43853468/49333234-6b23d500-f5bb-11e8-948d-1c0296e617c8.png)

Fig. 7. Scatter plot for Delta-GPP data.