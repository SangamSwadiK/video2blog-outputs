## Time Series Modeling in PyMC: A Deep Dive

This post explores time series modeling within the PyMC framework, demonstrating how to leverage its flexibility and power for advanced analyses. We'll begin with manual implementations and transition to the more streamlined `state_space` submodule.

## Manual Time Series in PyMC

While PyMC offers great flexibility, building time series models from scratch can be cumbersome. Consider a simple ARIMA(1,0,0) model:

```
X_t = ρ * X_{t-1} + ε_t
```

where `ε_t` is normally distributed with mean 0 and variance `σ²`.  Modeling this in PyMC requires defining priors for `ρ`, `σ`, and the initial state `X_0`, followed by using `pt.scan` for recursive calculations. This involves writing custom step functions and managing updates, making even simple models quite verbose.  [ So sort of as a motivating example, we'll use an ARIMA one which looks like this. X T is equal to rho of X T minus one plus some epsilons.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=759s)

<a href="https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=420.0s" target="_blank"><img src="test_images_directory/image_at_420.00.png" alt="  Example of PyMC code for manual ARIMA(1,0,0" width="450"/></a> implementation)

Although functional, this manual approach presents challenges for model selection, output retrieval (conditional vs. unconditional posteriors), data handling (missing values), and integration with standard regressions.

## Introducing the `state_space` Submodule

PyMC's `state_space` submodule simplifies time series analysis by wrapping this complex machinery into a more user-friendly interface, drawing inspiration from the `statsmodels` library.  Instead of manual construction, you define a `BayesianSARIMAX` object, specifying the model order and other parameters. [ What we can do instead is we can use the state space model.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=1029s)

This object provides instructions for declaring priors within a PyMC model.  You then call `build_state_space_graph` to link these priors with the underlying system of equations. This drastically reduces code complexity, allowing for a more iterative Bayesian workflow. [ A couple important details. So, every state space model comes with coordinates, and all of the coordinates, there's some default coordinates, you get these states, observed states and shocks, and then there will be special coordinates for each model.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=1179s)

## Kalman Filtering and Missing Data

Under the hood, `state_space` utilizes a Kalman filter, enabling seamless handling of missing data.  The Kalman filter intelligently switches between filtering and forecasting modes when encountering missing values, automatically imputing and updating the state estimates.  [ So, when you're using a common filter.  It's very easy to do that hidden state marginalization that I meant.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=1635s)  Furthermore, the Kalman smoother improves inference by incorporating future information, refining estimates in the presence of missing data. [ We can do better though. So if we use this smoother.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=1706s)

## Multivariate Time Series with VAR

The `state_space` module extends to multivariate time series with `BayesianVARMAX`.  Similar to the univariate case, you specify the model order and variable names.  However, VAR models require careful prior selection to ensure stationarity. The `stationary_initialization` argument helps manage this, but manual initialization of `X_0` and `P_0` may be necessary for complex models. [ But that's univariate models. So I want to shift gears now and look at multivariate.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=1898s)

<a href="https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=2864.0s" target="_blank"><img src="test_images_directory/image_at_2864.00.png" alt=" Example of a VAR model implementation using `state_space`" width="450"/></a>

The module provides convenient functions for forecasting and impulse response analysis, simplifying tasks that are typically quite involved with manual implementations.  It offers various options for impulse response analysis, including orthogonalized shocks and custom shock trajectories. [ Now one of the most important things about vars and big structural models are looking at impulse response functions.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=2537s)

## Structural Time Series Modeling

Structural time series modeling, similar to Gaussian Processes, allows combining different components (level, trend, seasonality, regression) to create complex models.  This modularity simplifies model building and interpretation. [ So now we go back to univariate analysis, we can look at this class of models called structural models or structural time series structural modeling.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=2811s)

<a href="https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=569.6s" target="_blank"><img src="test_images_directory/image_at_569.60.png" alt="  Decomposition of a time series into its structural components" width="450"/></a>

The `structural` module facilitates this by providing building blocks like `LevelTrend`, `Seasonal`, and `Regression` components. These can be combined using simple addition. The `extract_components` function allows isolating the contribution of each component, aiding in understanding model behavior. [ So okay, what can we do we want to look at the contributions from each sub component inside of our structural model.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=3158s)

Moreover, the inclusion of exogenous data through the `Regression` component enables scenario-based forecasting.  By supplying future values for exogenous variables, you can generate forecasts under different hypothetical scenarios. [ Now a new thing we can do is because we have exogenous data, we can do scenario based estimates.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=3241s)


## Custom State Space Models: The RBC Example

The flexibility of `state_space` extends to custom models. The example of a Real Business Cycle (RBC) model demonstrates this. Even though the RBC model is inherently nonlinear, linearization techniques allow its integration into the `state_space` framework. [ I have one more subject with three minutes to go or something so I'll go very fast and talk about a custom state space model](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=3405s)

By defining a custom class and implementing the `make_symbolic_graph` method, you can specify the model's structure and link it to the underlying Kalman filter machinery.  This opens doors for incorporating a wide range of models, even those with complex, nonlinear dynamics, into the streamlined workflow provided by `state_space`.  [ The real magic happens here in this make symbolic graph method.](https://www.youtube.com/watch?v=G9VWXZdbtKQ&t=202s)

The `state_space` submodule greatly enhances PyMC’s capabilities for time series analysis, bridging the gap between flexibility and usability. It allows for complex model building, efficient computation, and insightful post-estimation analysis, empowering users to tackle a wide range of time series problems with greater ease and efficiency.  Further development promises even more features and improved performance, making it an exciting area to watch within the PyMC ecosystem.
