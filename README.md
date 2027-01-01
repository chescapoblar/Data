## Question:
- Does age predict how much customers spend on Beauty?
- This is a learning project, so the focus is on understanding the method as well as the implications of the result.

## Methodology (What I tried):
1. Linear Regression of Total Amount on Age (Beauty only), which gave an R^2 score of 0.01. 
2. Plotted spending by gender to see a pattern, still a WIP and for exploration so I have no results as of yet.

## What I learned:
- Age alone explains very little of the variation in Beauty spend.
- Age may matter more in combination with other features, hence the separation by gender.

## What I'm unsure about:
- I've still yet to learn more about the method I've used, and develop the insight to notice gaps in my reasoning and practice. This entails:
    - knowing whether linear regression is the right method here, since I haven't checked its assumptions against this data.
    - knowing how to interpret R^2 and the slope correctly, wspecially when the fit is week.
    - knowing whether the gender split is a valid next step, or there's another method I'm overlooking. 

## Next steps:
- Build further conceptual understanding of regression before extending the model.

## Data:
- 'retail_sales_dataset.csv' is from https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset?resource=download, licensed under CC0: Public Domain.