Optimization is done individually for each plant functional type (PFT). For this the vegetation cover fractions (CVH and CVL data for high and low vegetation, respectively) and vegetation cover types (TVH and TVL data for high and low vegetation, respectively) are analyzed and the pixels with the dominant content of each PFT are selected. For example, if

<img src="https://latex.codecogs.com/svg.latex?\frac{\mathsf{CVH}}{\mathsf{CVH}+\mathsf{CVL}}>\mathsf{veg\_threshold}"/>,

a pixel is assumed to be representative for the high vegetation with the corresponding type being assigned from TVH map.

Thus, the general equation used in optimization is the following:

<img src="https://latex.codecogs.com/svg.latex?SIF\sim{H(x)}=a_\mathsf{pft}\cdot{GPP}_\mathsf{pft}+b_\mathsf{pft}"/>,

where <img src="https://latex.codecogs.com/svg.latex?x"/> is the vector of optimized parameters (<img src="https://latex.codecogs.com/svg.latex?a"/> and <img src="https://latex.codecogs.com/svg.latex?b"/>), <img src="https://latex.codecogs.com/svg.latex?H(x)"/> is the vector of modeled outputs, being fitted to match the SIF data through the optimization. Two different optimization methods have been implemented.

## One-step inverse matrix calculation

The optimal parameters are calculated with the formula:

<img src="https://latex.codecogs.com/svg.latex?x_\mathsf{post}=x_\mathsf{prior}+[H_\mathsf{ad}^tR^{-1}H_\mathsf{ad}+B^{-1}]^{-1}H_\mathsf{ad}^tR^{-1}∙(y-H(x_\mathsf{prior}))"/>,

where <img src="https://latex.codecogs.com/svg.latex?x_\mathsf{post}"/> and <img src="https://latex.codecogs.com/svg.latex?x_\mathsf{prior}"/> are the posterior and prior vectors of parameters to be optimized (<img src="https://latex.codecogs.com/svg.latex?a"/> and <img src="https://latex.codecogs.com/svg.latex?b"/>), <img src="https://latex.codecogs.com/svg.latex?y"/> is the vector of observations (SIF data), <img src="https://latex.codecogs.com/svg.latex?H(x)"/> is the vector of model outputs, <img src="https://latex.codecogs.com/svg.latex?R"/> and <img src="https://latex.codecogs.com/svg.latex?B"/> are the prior variances/covariances matrices, describing the errors (diagonal elements) and their correlations (non-diagonal elements) in observations and parameters, respectively. The correlations are difficult to assess properly, thus they are usually neglected, and so all non-diagonal elements are set to zero. Data uncertainties (<img src="https://latex.codecogs.com/svg.latex?R"/> diagonal elements) are defined as the root mean squared error (RMSE) between the prior model and the observations, parameters uncertainties (<img src="https://latex.codecogs.com/svg.latex?B"/> diagonal elements) are set in the run.def file as a scalar values or as a percentage of the prescribed range of variation (<img src="https://latex.codecogs.com/svg.latex?x_\mathsf{max}-x_\mathsf{min}"/>).

<img src="https://latex.codecogs.com/svg.latex?H_\mathsf{ad}"/> is the adjoint operator of the Jacobian matrix of <img src="https://latex.codecogs.com/svg.latex?H"/>, having a form of m x n matrix (n &mdash; number of optimized parameters, m &mdash; number of observation points) with each column representing a vector of the model outputs derivative versus the corresponding optimized parameter. Following the above equation we can conclude that:

<img src="https://latex.codecogs.com/svg.latex?\frac{dH(x)}{da_\mathsf{pft}}=GPP_\mathsf{pft}"/>,

<img src="https://latex.codecogs.com/svg.latex?\frac{dH(x)}{db_\mathsf{pft}}=1"/>,

For the inverse matrix method, depending on the prescribed errors on observations and parameters, it is possible that the posterior parameter values go out of the given ranges of variation. They will be clipped then to the closest prescribed limit. If you need to force the posterior estimates to be within the ranges of variation, consider the use of the L-BFGS-B optimization method.

## L-BFGS-B gradient-based method

The L-BFGS-B variational approach relies on the minimization of a misfit function:

<img src="https://latex.codecogs.com/svg.latex?J(x)=(y-H(x))^tR^{-1}(y-H(x))+(x-x_\mathsf{prior})^tB^{-1}(x-x_\mathsf{prior})"/>.

The minimum of <img src="https://latex.codecogs.com/svg.latex?J(x)"/> is found by an iterative process, where at each iteration the L-BFGS-B minimization function (implemented in SciPy package) is called to estimate a new set of parameters <img src="https://latex.codecogs.com/svg.latex?x"/>. The method requires as an input the value of misfit function <img src="https://latex.codecogs.com/svg.latex?J(x)"/> for the current parameter vector <img src="https://latex.codecogs.com/svg.latex?x"/> and its gradient:

<img src="https://latex.codecogs.com/svg.latex?\nabla_xJ(x)=2H_\mathsf{ad}^tR^{-1}(H(x)-y)+2B^{-1}(x-x_\mathsf{prior})"/>

The optimization stops when either the number of the cost function evaluations reaches "maxfun" value (set to 100 by default) or the change of the projected gradient is less than "pgtol" value (set to 1E-05 by default).
