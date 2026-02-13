### Market Structure Detection
This project demonstrates how Singular Value Decomposition (SVD) and Principal Component Analysis (PCA) can be used to analyze financial market data, identify latent regimes, and detect structural breaks in time series data.

The script generates synthetic market data with distinct behaviors, projects it into a reduced-dimensional space, and uses geometric properties (distances and angles) to track market stability.

**Project Overview**
In the jupyter notebook, I tried to separate all the key parts of the project to simplify the view, if someone is going to look at it after me.

The .py file represents a more realistic and detailed example of the usage. I also added some charts and figures for simple presentation of the idea.

**What it actually shows:**

Regime Identification: Can we distinguish between a "Bull Market" and a "Crisis" just by looking at asset correlations?

Dimensionality Reduction: How much information do we lose if we compress the market into just 2 or 3 factors?

Transition Detection: Can we detect when the market changes regime by measuring the angle between consecutive days?

Disclaimer: I was too sick of creating my own text for this readme file, so around 80% of it is created by AI. I'm sorry :(