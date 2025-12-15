## Predicting Train Arrival Times with Bayesian Modeling

This post explores a practical application of Bayesian modeling: predicting the time until the next train arrives based on the number of people waiting on the platform. This example, using Boston's Red Line subway, demonstrates how a Bayesian model can reflect our intuitive reasoning about such scenarios. [ Welcome everybody to our webinar on Bayesian modeling...](https://www.youtube.com/watch?v=5naJMA561GI&t=0s)

## The Red Line Problem: A Bayesian Approach

The core idea is to infer the remaining time until the next train based on the observed number of passengers waiting. Intuitively, fewer people suggest a recent train, while more people indicate a longer wait—unless there's a service disruption, in which case a large crowd could mean a significant delay.

<a href="https://www.youtube.com/watch?v=5naJMA561GI&t=451.0s" target="_blank"><img src="test_images_directory/image_at_451.00.png" alt=" Illustration of crowded subway platform with people looking at their watches." width="450"/></a>

Our goal is to build a Bayesian model that captures this intuition and provides a probabilistic prediction, not just a single point estimate.  This posterior distribution will represent all possible remaining times and their associated probabilities. [  So here's the goal. Based on the number of people waiting on the platform, we're going to predict the time until the next train.](https://www.youtube.com/watch?v=5naJMA561GI&t=340s)

## Building the Model: From Intuition to Code

The model construction involves several steps:

1. **Prior for Gap Time:** We start with a prior distribution for the time between trains (gap time).  Real-world Red Line data provides observed gap times, which we can use to estimate a continuous distribution using Gaussian Kernel Density Estimation (KDE). However, a random arrival at the station is more likely to occur during a longer gap time (inspection paradox). Therefore, we use a length-biased version of the KDE to create the prior. [ So first thing I want is a prior distribution for gap time...](https://www.youtube.com/watch?v=5naJMA561GI&t=1924s)

2. **Connecting Gap Time to Passengers:**  Given the gap time, the elapsed time since the last train is uniformly distributed between zero and the gap time.  Assuming a Poisson arrival process for passengers, the number of passengers observed depends on the elapsed time and the passenger arrival rate. [ So let me take you through my thought process step by step.](https://www.youtube.com/watch?v=5naJMA561GI&t=2587s)

3. **Predicting Remaining Time:** The remaining time is deterministically calculated as the difference between the gap time and the elapsed time.

4. **Arrival Rate:** Initially, we assume a known, relatively precise arrival rate based on long-term observations, represented by a normal distribution. [ And the last piece is what's the arrival rate?](https://www.youtube.com/watch?v=5naJMA561GI&t=754s)

These components are combined into a probabilistic programming model (pseudocode initially, then translated to PyMC) incorporating the observed number of passengers as data. [ So this now is very close to what you would put into a PyMC model.](https://www.youtube.com/watch?v=5naJMA561GI&t=827s)

## Model Evaluation and Refinement

Running the PyMC sampler (using the No-U-Turn Sampler) on a test case (10 observed passengers) produces promising initial results.  We then examine the posterior distributions, trace plots, and summary statistics, including effective sample size (ESS) and R-hat, to confirm convergence and mixing. [ So I'm going to run the sampler. And this is the sampling magic...](https://www.youtube.com/watch?v=5naJMA561GI&t=936s)

<a href="https://www.youtube.com/watch?v=5naJMA561GI&t=1043.0s" target="_blank"><img src="test_images_directory/image_at_1043.00.png" alt="  Posterior distributions and trace plots from the initial model." width="450"/></a>

The initial model performs well, but we explore alternative prior distributions for gap time, considering computational cost, robustness, and fit. We test a Gaussian and a log-normal distribution, ultimately finding the log-normal to be a reasonable compromise.  [ So let's start in on that interpolated prior.](https://www.youtube.com/watch?v=5naJMA561GI&t=1560s)

Next, we relax the assumption of a known arrival rate, using a gamma prior instead. This introduces the possibility that a high number of passengers is due to a high arrival rate rather than a long gap time, leading to an interesting “banana of ignorance” in the joint posterior distribution. This indicates that the model can’t definitively distinguish between the two explanations.  [ I want to come back now to the second bullet point that I mentioned...](https://www.youtube.com/watch?v=5naJMA561GI&t=1929s)

<a href="https://www.youtube.com/watch?v=5naJMA561GI&t=2178.0s" target="_blank"><img src="test_images_directory/image_at_2178.00.png" alt=" The banana of ignorance in the joint posterior." width="450"/></a>

Finally, we refine the model to capture the intuition that a very large number of passengers suggests a service disruption and thus a longer remaining time. We achieve this by using a Student's t-distribution for the logarithms of gap times, creating a longer-tailed prior. This modification yields a model that aligns more closely with real-world expectations. [ Okay. The last piece of this was this Bayesian intuition we have...](https://www.youtube.com/watch?v=5naJMA561GI&t=2205s)


## Key Takeaways and Resources

This example highlights the iterative process of Bayesian model development. We started with a simple model and incrementally refined it, checking diagnostics and comparing results against domain knowledge.  Key points to remember include using positive-valued distributions for positive quantities and considering the impact of tail behavior.

[ So those are the five models.  We've walked through this process for developing Bayesian models.](https://www.youtube.com/watch?v=5naJMA561GI&t=2434s)

The Jupyter notebook with the full code and analysis is available on Colab.  Further resources include *Think Bayes*, *Probably Overthinking It*, and the PyMC documentation. Finally, the Intuitive Bayes guide provides a comprehensive overview of modern Bayesian workflows.  [  Last thing I'll do is suggest a couple of resources for learning more...](https://www.youtube.com/watch?v=5naJMA561GI&t=2518s)


Understanding Bayesian modeling techniques empowers us to build models that not only predict but also reflect our nuanced understanding of the real world.
