# Butterfly Ballot and Election Results in Palm Beach County: A Hypothesis Testing Analysis

## Overview

In the 2000 U.S. presidential election, voters in Palm Beach County reported confusion regarding the "butterfly ballot" design. 
Some observers suggested that this ballot layout may have led certain Democratic voters to unintentionally select Reform Party candidate Pat Buchanan instead of Democratic candidate Al Gore. 

Given that George W. Bush won the presidency by a narrow margin of fewer than 400 votes in Florida, this issue has been widely discussed in relation to the final outcome.

This statistical project investigates whether the number of votes received by Pat Buchanan in Palm Beach County was statistically anomalous compared to voting patterns in other counties.

## Methods
- fitting linear regression model
- hypothesis testing
- prediction interval
- assessing conditions
- transformation
- confidence interval

The primary model uses Bush vote counts to predict Buchanan vote counts across counties. Palm Beach County is then evaluated relative to the fitted regression model.

## Dataset
The data set comes from The Statistical Sleuth, which provides 2000 US presidential election vote counts by county in Florida. 

In particular, it includes specific number of votes in each county in Florida for George W. Bush and Pat Buchanan.

## How to run
Render the Quarto (.qmd) document to reproduce the full analysis.

## Results
A statistically significant linear relationship was found between Bush’s vote counts and Buchanan’s vote counts across Florida counties.

Using the fitted regression model, the predicted number of Buchanan votes for Palm Beach County is substantially lower than the observed value. The observed Buchanan vote count falls outside the prediction interval derived from the model, suggesting that Palm Beach County is an outlier relative to voting patterns.

Based on the model’s prediction, approximately 592 votes would be expected for Buchanan in Palm Beach County. The observed vote count exceeds this prediction by roughly 2,800 votes.

While this statistical analysis indicates an abnormally high number of Buchanan votes in Palm Beach County, it does not establish causation.

