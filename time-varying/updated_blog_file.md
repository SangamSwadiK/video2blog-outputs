## Time-Varying Coefficients in PyMC Marketing Mix Models (MMMs)

This post explains why time-varying coefficients are crucial for accurate marketing mix models (MMMs) and how they're implemented in PyMC Marketing.  We'll explore the underlying concepts and demonstrate their practical application.

## Why Time-Varying Coefficients Matter

A basic MMM is essentially a linear regression: Sales = ROAS * Spend + Baseline Sales.  However, this simplistic model overlooks key dynamics.  Marketing saturation means that doubling spend rarely doubles sales.  We address this with saturation functions (like tanh or sigmoid) applied to spend.  Furthermore, marketing has a carryover effect (ad stock) where spend continues influencing sales over subsequent periods.  This necessitates ad stock transformations.

Even with these additions, standard MMMs can mispredict sales due to unmodeled time-varying factors.  For instance, baseline sales might fluctuate seasonally, or a rainy summer could reduce outdoor ad effectiveness.

<a href="https://www.youtube.com/watch?v=2biNgpUpLik&t=649.0s" target="_blank"><img src="test_images_directory/image_at_649.00.png" alt=" A graph showcasing the seasonality of a product's sales" width="450"/></a>

## Modeling Time-Varying Effects

To capture these dynamics, we introduce time-varying multipliers.  We multiply both baseline sales and ROAS by these multipliers, represented as functions of time (M(t)).  These functions, implemented as Gaussian Processes (GPs), allow flexible adaptation to the data.  Specifically, we utilize Hilbert Space Gaussian Processes (HSGPs), a computationally efficient parametric approximation of GPs.  This enables us to model both time-varying baseline sales and time-varying marketing effectiveness.

<a href="https://www.youtube.com/watch?v=2biNgpUpLik&t=1118.0s" target="_blank"><img src="test_images_directory/image_at_1118.00.png" alt=" A mathematical representation of a linear regression incorporating time-varying multipliers for both baseline sales and ROAS" width="450"/></a>


## PyMC Marketing Implementation

PyMC Marketing makes implementing time-varying coefficients straightforward. Simply set `time_varying_intercept = True` and/or `time_varying_media = True` when instantiating the `DelayedSaturatedMMM` model. The API handles the rest.

[ Currently it's named delayed saturated mm. These are variables that you have to answer...](https://www.youtube.com/watch?v=2biNgpUpLik&t=1270s)

## Exploring the Notebook

The provided notebook demonstrates using time-varying parameters with PyMC Marketing across different scenarios:

* **Seasonal target:** Captures yearly seasonality.
* **Upward trending target:** Models a consistent growth trend.
* **Unexpected events target:** Handles sudden drops and rises in sales.

The notebook also shows how to use time-varying media contributions, demonstrating accurate fits, even out-of-sample.  It's an excellent starting point for experimentation. You can find it in the repository under `docs/source/notebooks/mmm/mmm_tvp_example`.

[ So this is what the notebook looks like in VS Code](https://www.youtube.com/watch?v=2biNgpUpLik&t=1294s)

## Key Considerations

* **Regularization:** The length scale parameter of the HSGP is the primary regularization tool.  Adjust it to control the "wiggliness" of the time-varying function.
* **Prior Selection:**  Leverage domain knowledge and data sources like last-click attribution to inform priors.  Experimentation results can further refine prior settings.
* **Model Structure:**  Building an effective MMM is an iterative process.  Use cross-validation and out-of-sample performance to guide model structure choices.

Integrating A/B testing results directly into the model via observations of the latent GP significantly enhances calibration.  This is a powerful technique for improving model accuracy.  [ So that's something that we actually did with like great success. And I think, I mean, to my knowledge, we were the first people to do it in the HelloFresh case study where they had run lift tests…](https://www.youtube.com/watch?v=2biNgpUpLik&t=3264s)


Future developments for PyMC Marketing include time-varying coefficients for individual channels and more sophisticated model building blocks to handle upper and lower funnel effects and additional business metrics. These enhancements will further empower marketers to gain deeper insights and optimize their strategies.  [ Will there be an update of the MMM model to differentiate between upper and lower funnel channels?](https://www.youtube.com/watch?v=2biNgpUpLik&t=3401s)
