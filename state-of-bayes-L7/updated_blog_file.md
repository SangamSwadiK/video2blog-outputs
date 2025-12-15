## Modeling Time Series with Gaussian Processes: Seasonality, Trends, and Practical Applications

This post delves into the practical application of Gaussian Processes (GPs) for modeling time series data, focusing on how to handle seasonality and trends.  We'll explore techniques to incorporate these complex dynamics into a GP model and discuss strategies for efficient implementation.

## Understanding Seasonality in Time Series

Real-world time series data often exhibit seasonality—recurring patterns at regular intervals. While traditional methods like STL decomposition can identify these patterns, they often provide only point estimates.  GPs offer a more flexible approach, allowing us to model seasonality, trends, and other effects within a unified Bayesian framework.  This allows for estimating critical parameters like length scales, which quantify the stability of the process over time. [ With Gatton processes, you're much more flexible in terms of what you can accomplish.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=213s)

Time series can be decomposed into several parts:

1. **Non-Periodic (Structural):** This captures trends and other influences not directly tied to time periodicity, such as external regressors.
2. **Periodic:** This encompasses the seasonal patterns, whether they are weekly, monthly, or yearly.
3. **Holidays/Events:** Specific events can be incorporated as additional inputs.


## Gaussian Processes: A Refresher

A Gaussian Process is essentially a very large multivariate normal distribution, characterized by a mean function and a kernel function.

* **Mean Function:**  Often represents contributions from external variables or trends, reflecting the expected value of the observed variable.  [ The mean function, it is usually meant to have additional regressors like linear regression from external variables, structural variables.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=488s)
* **Kernel Function:**  Measures the similarity between time points, influencing how strongly correlated different time steps are.  [  The covariance function, referred as k, is meant to figure out what is the similarity between time points.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=511s)

Within the non-periodic component, various growth models can be incorporated, like linear, exponential, or change point models. This allows the GP to capture the underlying evolution of the observed variable. [ In the non-m periodic part, you can put growth models, linear trends, many of them, or change point models.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=561s)

## Modeling Holidays and Periodicities

Holidays can be modeled using Boolean masks, indicating their occurrence.  To account for the distributed effect of a holiday, we can introduce lags, essentially convolving the holiday mask with a function representing the decay of the holiday's influence over time. [  Traditionally, holidays are represented as a Boolean mask over the time series.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=750s)

Periodicities, whether yearly, quarterly, monthly, or weekly, are incorporated using periodic kernels. Each periodic component requires an associated weight (alpha) to scale its contribution to the overall kernel.  A useful prior for these weights is the R2D2 prior, which constrains the total variance. [  Most commonly used are monthly seasonalities and weekly seasonalities. Those are usually periods when people get their salary in the same period of the month, in the same part of the month,  and go to do shopping, spend their money, change their behavior.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=963s)

A rule of thumb for setting length-scale parameters in periodic kernels is to use values proportional to the period length (e.g., 3 days for weekly, 7 days for monthly).  [  When it goes to specify length-scale parameters in the kernel, there is a rule of thumb.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=1044s)

## Case Study: Modeling CO2 Levels

Let's illustrate these principles with the example of modeling atmospheric CO2 levels. This time series exhibits a clear upward trend, likely exponential, and a yearly seasonality.

First, we establish a reasonable growth model, using a log-log transformation to handle the exponential trend.  Carefully chosen priors are crucial to prevent unrealistic predictions. [  If we were to do it properly, step by step, or adding complications one step stepwise, we first need to decide on the junk model...](https://www.youtube.com/watch?v=GLbuVeqoagk&t=190s)

<a href="https://www.youtube.com/watch?v=GLbuVeqoagk&t=636.0s" target="_blank"><img src="test_images_directory/image_at_636.00.png" alt=" Prior predictive plots illustrating the effect of different prior choices for the CO2 growth model." width="450"/></a>

After validating the trend model, we add the yearly seasonality using a periodic kernel. We can further enhance the model by incorporating a multiplicative exponential kernel, allowing the seasonal pattern itself to change slowly over time. [ For CO2 data, the only seasonal effect that makes sense is probably yielding.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=917s)

<a href="https://www.youtube.com/watch?v=GLbuVeqoagk&t=866.0s" target="_blank"><img src="test_images_directory/image_at_866.00.png" alt=" Posterior predictive plot showing the model fit with and without the seasonal component." width="450"/></a>

## Latent Gaussian Processes: Stochastic Volatility

Gaussian Processes can also model latent variables.  An example is stochastic volatility, where the variance of returns is a latent factor influencing observed returns in financial data.  [ The next cool example about Gaussian processes is that they can not only represent observed variables, but latent variables.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=118s)  This involves making assumptions about return and volatility behavior and specifying appropriate priors.  [  And with stochastic volatility sliding window, it's okay to estimate this volatility changing in time.  But there are a lot of models where this time dependent latent parameter is hidden very far from observed variables.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=183s)

## Efficient Computation with Hilbert Space Gaussian Processes (HSGPs)

Traditional GPs have cubic computational complexity, becoming computationally expensive for long time series.  HSGPs provide a powerful approximation, achieving near-linear complexity.  [  recent addition to PIMC is HSGP Gaussian process.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=796s) This involves representing the GP in a Hilbert space using a basis of functions, often harmonic functions.  [  HSGP is translated as an abbreviation of Hilbert space Gaussian process, HSGP.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=822s)

Key parameters for HSGPs include the extrapolation boundary and the number of basis functions. [ There are some parameters that still need to be, elaborated on in this HSGP approximation.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=1042s)

## Case Study: Rolling Regression with Gaussian Processes

Another application of GPs is rolling regression, where the relationship between variables changes over time. An example involves modeling the relationship between gold prices and gold extraction costs. Instead of a Gaussian random walk, which can wander uncontrollably, we can use a Gaussian Process to model the evolving relationship, enabling us to estimate the average dependency and its variation over time.  [  So the rolling regression example.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=87s) This model can be efficiently sampled using libraries like NumPy or JAX on CPUs. [  We have five minutes and I can actually spend a couple of more minutes to run JAX. So that's not an issue.](https://www.youtube.com/watch?v=GLbuVeqoagk&t=1099s)

<a href="https://www.youtube.com/watch?v=GLbuVeqoagk&t=129.18s" target="_blank"><img src="test_images_directory/image_at_129.18.png" alt=" Visualizations of the evolving dependency between gold price and extraction cost over time." width="450"/></a>


Understanding Gaussian Processes opens the door to modeling complex time-series phenomena and latent variable interactions. The use of HSGPs further enhances the practical applicability of these methods by enabling efficient computation, even for long time series.
