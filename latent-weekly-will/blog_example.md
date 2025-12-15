## Modeling Weekly Calendar Data with Latent Calendar Allocation

This post details a novel approach to modeling weekly calendar data using Latent Dirichlet Allocation (LDA), focusing on its application in marketing and the insights gained.  This is part of our ongoing series exploring practical Bayesian modeling techniques.

## Understanding the Problem: Weekly Calendar Data

We often encounter time-stamped data, yet analyzing the inherent patterns within weekly cycles remains a challenge.  Consider Chicago Divvy bike trip data between May 1st and July 30th (LINK: So I'm going to get started. I'll share my screen. You should see my slides.), focusing on two stations: one near the lake and another near the Willis Tower.  Visualizing this data as calendar slices reveals distinct usage patterns. One station shows clear commuter behavior, while the other exhibits more weekend-focused activity (LINK: So these are two calendar slices. I'm using a Monday-based start of the week. So Monday, Tuesday, and then the weekend is going to be this last bit.).  Even with limited data per user, a single trip at an unusual time provides valuable context.


(IMAGE: Here is a visualization of the Chicago Divvy bike trip data, showing the differences in usage patterns between the two stations.)

## Modeling Weekly Data with PyMC: A Probabilistic Approach

The key is to model the data generation process. Initially, we might consider a simplistic model with uniform distributions for day of the week and time of day (LINK: So with this, I wanted to try to visualize and generate the data that would make this calendar. So here, I'm seeing that there's two dimensions. There's the day of the week, and then there's the time of day. And for those who are not that familiar with PyMC, where there's a OR, this should be fairly straightforward.).  However, this doesn’t capture the observed patterns.  To improve the model, we can replace the uniform distributions with more suitable alternatives—for instance, a cyclical distribution for time of day.

To simplify, we can treat both day of the week and time of day as categorical variables.  This allows us to represent the data as a single 24 x 7 grid.  Using PyMC's API, this reshaping and manipulation is straightforward (LINK: So this is a, just through the PyMC API, it's very easy to do. I have that kind of one dimension for 24 times 7, and if I want to look at the day of the week or the time of the day, I can just derive that using these vector calculations and the operations that we, that will also work on these objects.).


## Leveraging Latent Dirichlet Allocation (LDA)

Observing overlapping events, we can approximate the data by binning events and representing them using colors (LINK: So we saw some overlaps in the events that were happening, and here instead of these dark gray regions, I just binned them and I put them into a, just describe, displaying them through colors.). This highlights the differences in usage patterns between the stations.  We can model this using a multinomial distribution for each station, conditioned on the number of events. This leads us to consider LDA, which is a mixture of multinomials (LINK: The cool thing is is that latent density allocation is just a mixture of multinomials.). LDA's inherent flexibility and availability in libraries like scikit-learn make it an attractive choice.

## Implementing LDA for Calendar Data

We use the LDA implementation in scikit-learn, leveraging its `fit` and `transform` methods to learn the latent components.  These components represent different behavioral patterns or “personas” (LINK: And like I mentioned before, people can be one of them, some of them, or all of them. We're leaving out the, that you're none of them, because maybe just some noise at the end, but you can imagine if there's enough, then someone will, enough kind of categories, then someone will fall into maybe at least one of them.).  From these components, we can derive probability distributions for each calendar, marginalizing out the components to obtain a representation in the original space (LINK: And this last bit which I put in here was just, since there will be a certain number of components, looking at how probable is each one. So the process then becomes defining a vocabulary using the typical LDA jargon.). This approach dramatically reduces the data size, from millions of rows to a few thousand (LINK: Interestingly enough, this is a kind of a massive reduction in data. So we have this 6.2, or about 6 million rows before, and this just goes down to this almost 1500, and all of these will sum up to that 6 million.).


(IMAGE: Visualization of the latent components learned by LDA, showing different weekly patterns.)


## Latent Calendar Package and its Applications in Marketing

The resulting calendar displays probability distributions for each component, revealing distinct weekly patterns (LINK: But we can see that these components are pulling out some of this behavior that we were seeing in some of these examples. For instance, component 0 has this commuter maybe going to work and leaving work with some maybe noise here.).  Importantly, these patterns emerge at the document level, whether it’s a station or a user.  The `LatentCalendar` package provides a straightforward API for this process, taking timestamps as input and returning the resulting calendar distribution.  The package is available via pip.


(IMAGE: Example of the output generated by the LatentCalendar package.)


The insights gained are readily applicable to marketing.  For example, understanding when users are most active allows for personalized outreach.  This complements existing models that estimate how often an event will reoccur, providing a more complete picture of user behavior (LINK: But for the latent calendar, this is addressing this flip side of this question. So if you know something's happened, when is this going to happen? So specifically when during the week is something going to happen.).  Furthermore, it can be integrated into customer lifetime value (CLV) modeling by incorporating the frequency of user activity.

## Future Work and Conclusion

Future development of the `LatentCalendar` package includes creating a fully Bayesian model using PyMC, exploring the use of different priors, and developing methods for calculating conditional probabilities.  The simplicity and interpretability of this approach, coupled with the readily available tools from scikit-learn, make it a powerful method for analyzing weekly calendar data across various applications.
