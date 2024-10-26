
# Health and survival transition data for three health states

## Health and survival probabilities ## 

This directory contains estimates for a model with **three** health states which
are formed by combining the original five health states as follows:
-   Best: obtained by merging "excellent", "very good"
-   Middle: equivalent to the original "good" health
-   Worst: obtained by merging "fair" and "poor"

### Transition probabilities at two-year horizons ###

The next four graphs show the _two-year_ probabilities of transitioning
between the three health states _conditional_ on survival,
as well as the survival probability for each initial health state and age.
The model estimates _annual_ probabilities from biennial HRS data,
so when comparing the estimates to raw data, these need to be transformed
to two-year horizons.

The estimation is performed separately by
race and gender for the male/female and black/nonblack subpopulations.

Shaded areas represent bootstrapped 95% confidence intervals (not included
in the data files).

#### Male/nonblack ####
![male/nonblack](images/trans_prob_nonblack_male_T2.png)
#### Female/nonblack ####
![female/nonblack](images/trans_prob_nonblack_female_T2.png)
#### Male/black ####
![male/black](images/trans_prob_black_male_T2.png)
#### Female/black ####
![female/black](images/trans_prob_black_female_T2.png)


## Transition probabilities at one-year horizons ##

The next two graphs show the _annual_ transition probabilities which
correspond to the contents of the data files.

#### Male/nonblack and female/nonblack ####
![nonblack](images/trans_prob_nonblack_T1.png)
#### Male/black and female/black ####
![black](images/trans_prob_black_T1.png)

***

## Empirical health distribution ## 

To perform simulations using the above transition and survival probabilities,
an initial health distribution is required.

-   We provide the empirical distribution over health at age 50-51 and 
    age 70-71 observed in the HRS in the files 
    [CSV/H3_dist_health.csv](CSV/H3_dist_health.csv) 
    or 
    [Excel/H3_dist_health.xlsx](Excel/H3_dist_health.xlsx)
    for black/nonblack and male/female groups.
-   These population shares are computed from the estimation sample using
    the respondent-level weights.
