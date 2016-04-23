# Margin-based Object Network (MONK)
## An Interactive Machine Learning System

Interactions with an intelligent system have multiple levels:

1. User would like to make a prediction on a concept, e.g., click-through-rate (CTR). The system needs to know:
  * Raw data, e.g., a piece of Ads and a user
  * Features to be extracted from the raw data, e.g., user's interests, Ads keywords
  * Model and its parameter configuration, e.g., linear model
  * Objective function to specify, e.g., logistic function
  * Labels, positive and negative

2. User would like to interact with system, e.g., click on the Ads provided, or dismiss. The system needs to know:
 * Does the click represent a positive example? And how strong of the representation?
 * Is it a duplicate?
 * Is it a spam?

3. User would like to investigate the performance of the system:
 * What is the current accuracy?
 * What are the most influential features?
 * Why some examples failed?

4. User thought what if a new feature is used? The system needs to answer:
 * Will this improve the prediction?
 * Will this help the system identify another new feature to improve the prediction?

5. User would like to share the model with other users. The system needs to know:
 * Do you allow other users' label contributing to your own model?
 * Do you allow other users' features contributing to your own model?
 * How do you evaluate your groupie's contributions?

6. User would like to fork another user's model. The system needs to know:
 * Would you like to contribute your labels to the parent model?
 * Would you like to follow the parent model closely? How close it should be?
 * Would you like to contribute your new features to the parent model?

