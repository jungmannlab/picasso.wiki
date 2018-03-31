## 3D-Calibration
### Theory

3D Calibration is performed by an adapted version of the 2008 Science paper by Huang `Three-dimensional Super-resolution Imaging by Stochastic Optical Reconstruction Microscopy`.

### Calibrating z
After entering the step size, picasso will calculate the mean and the variance for sigma_x and sigma_y for each z position. Localizations that are not within one standard deviation are discarded. A six-degree polynomial is fitted to the mean values of x and y.

* mean_sx = c<sub>x</sub>[6]z<sup>0</sup> + c<sub>x</sub>[5]z<sup>1</sup> .. + c<sub>x</sub>[0]z<sup>6</sup>
* mean_sy = c<sub>y</sub>[6]z<sup>0</sup> + c<sub>y</sub>[5]z<sup>1</sup> .. + c<sub>y</sub>[0]z<sup>6</sup>

The calibration coefficients are stored in the yaml file and contain the parameters of c<sub>x</sub> and c<sub>y</sub>.
The first entry being c[0], the last being c[6]. 

### Fitting z
For each localization, sigma_x and sigma_y is determined. Similar to the Science paper, the following equation is used to minimize the Distance D:
* D = (sx<sup>0.5</sup> - wx<sup>0.5</sup>)<sup>2</sup> + (sy<sup>0.5</sup> - wy<sup>0.5</sup>)<sup>2</sup>
with w being c[6]z<sup>0</sup> + c[5]z<sup>1</sup> .. + c[0]z<sup>6</sup>



