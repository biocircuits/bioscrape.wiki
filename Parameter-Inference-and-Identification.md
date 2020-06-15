# Bayesian Parameter Inference

Bioscrape can be used to run Bayesian parameter inference. To get started, make sure you have Python `emcee` package installed in your environment. [`emcee`](https://emcee.readthedocs.io/en/stable/) is an implementation of a Markov chain Monte Carlo (MCMC) method that can be used for parameter estimation. Ready-to-run examples are available in bioscrape to help you learn the various tools available with bioscrape inference package:

1. Fitting noisy data to a linear Model (y = mx + b) - This is a replica of an [example](https://emcee.readthedocs.io/en/stable/tutorials/line/) demonstrated in the emcee package documentation - but with bioscrape.
2. Parameter estimation of a Birth-death process ($\varnothing \rightarrow X \rightarrow \varnothing$)
3. Using multiple trajectories, time points, and initial conditions in your experimental data is very easy with bioscrape inference. An example demonstrating this is available in the inference examples directory.
4. Stochastic inference (to run stochastic simulations for likelihood computation) options are available as well - simply set the `sim_type` to stochastic and that's it. Check out the related example to learn how to use it.


Tutorial style Jupyter notebooks are available in [this folder](https://github.com/biocircuits/bioscrape/tree/master/inference%20examples) for all of the above examples.