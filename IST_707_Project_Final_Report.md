Kalen Muehlig, Owen St.Onge, Justin Muttreja
Professor McSweeney
IST 707
9 December 2026

# How much money should Tarik Skubal receive this offseason? A Study From the Perspective of the Chicago Cubs

## Introduction (Problem and Stakeholders)

A majority of the financial resources that Major League Baseball teams put towards data analytics contribute to projecting player performance into the future and eventually player future monetary contract evaluation. Major League Baseball teams are constantly working to get players at a discount and to discover hidden talent before the rest of the league, especially younger or amateur players. For elite and established players, contract evaluation is about not overpaying a star player rather than finding hidden talent.

Tarik Skubal is a starting pitcher who entered the 2026 season coming off back-to-back Cy Young Award winning seasons (awarded to the best pitcher in the league) and is a consensus top ten player in the sport. At the time of the start of this project, Skubal was a free agent, meaning he has the ability to sign a contract with any team who offers him one. There is no doubt that Skubal is the top free agent in the 2027 free agent class and the team who adds him to their roster could instantly turn into a contender. That being said, there is still risk associated with signing such a star. If the team has already paid a premium for production it isn't getting it can put them in a hole for a number of years. Hence, a team needs to use all the available data to make informed decisions when considering signing a star.

Posing as the front office of the Chicago Cubs for this project, we need to determine Skubal’s objective monetary worth. The Chicago Cubs are a team that usually spends big money as they have the 7th highest payroll in the MLB in 2026, but are financially responsible compared to the teams at the top and are unlikely to give a large overpay to a single player in free agency. We, as the Cubs, will create machine learning models to place value on Skubal and determine what the maximum contract we would offer him is.

Our main stakeholders are the upper management of the Cubs’s front office as well as the ownership group. The General Manager and President of Baseball Operations are two examples of Cubs upper management who will directly use these predictions. These are positions within a baseball front office that are responsible for making the roster-building decisions and use internal player projections to aid them in every decision. A secondary stakeholder will be Skubal’s agent, Scott Boras, as he also needs to be convinced that what we value him at is accurate and not underselling him. Scott Boras is known as the most powerful agent in MLB history and has a reputation for getting his players the best deals, so it is important that if we were to offer Skubal a contract that we have data to back up our decisions. This way, Boras may be less likely to attempt to drive up the price. Due to both of these stakeholders, it is not only important that we can predict what Skubal should get paid, but we should also be able to explain why. This is a very important part of the negotiation process as being able to explain what influences these projections is what will help the General Manager and Cubs ownership group make that informed decision as well as prevent Skubal’s agent from seeking a higher monetary value for no justifiable reason.

## Related Work

Predicting MLB contracts is something that has been done numerous ways by different people. There are many common ways of predicting a player’s contract with the most popular being based on a player’s future projected WAR output. WAR (Wins Above Replacement) is a common measure used to quantify how many wins a player is bringing to a team relative to a replacement level player. This measure looks at a variety of aspects of the game such as a player’s production on the plate as well as their effectiveness in the field. Fangraphs currently has the market set at 8 million dollars per 1 WAR, so if a player finished the season with 5 WAR, they would be worth 40 million dollars for that season[^1]. This idea is taken and applied to a player’s future projected WAR, so if a player is projected to have 25 WAR over the next 7 years, then a player would be projected to receive a 7 year/200 million dollar contract with this methodology. This was common practice for many years and as of recently this idea has evolved as dollar/WAR is no longer standard across all players. As has been observed with the previous free agent class, superstar players went for a higher dollar/WAR amount compared to replacement or above average player as from 2020-2023, free agents who were projected over 2 WAR received over 40% more dollar/WAR than players who were projected between 0 and 1 WAR[^2]. This non-linearity in dollar/WAR value has been something that many older models have not implemented which can make a great addition to the new models we intend to build.

Going along the lines of projecting based on WAR, aging curves are another common component to contract projections. These look at the fluctuations in player performance as they age[^3]. Many aging curves typically have a concave down like shape, where a player sees an increase in performance from their early 20s to their peak which is their late 20s-early 30s, and then a decline in performance as they age into their 30s. These are commonly used in WAR projections to see how a player’s WAR will increase or decrease as they age. Similar to how dollar/WAR changes over time, aging curves can also age across time as players from the 1990s have different aging curves than the players who play today[^4]. This is similar to why constantly updating the aging curve to see what new patterns or trends emerge can be very important as older curves tend to be less reliable estimates[^5].

It should be noted that in our case we may be dealing with an unprecedented contract. Skubal is expected to get the highest free agent contract for a pitcher in MLB history other than Shohei Ohtani, who commanded more money as he is both a pitcher and a hitter[^6]. This can be explained by the fact that he may be the best free agent pitcher in MLB history, inflation, and by the fact that his agent Scott Boras is always looking to break contract records. It was reported that before some injury concerns, Scott Boras was offered a $400 million contract, so speculation is that after the injury concerns that Skubal may command north of $350 million, which would be a record breaking contract[^7]. Our job is to evaluate Skubal fairly and propose a contract that reflects his talent. From there, the General Manager, Director of Baseball Operations, and Cubs ownership group can decide if any extra expense is worth it to sign the star free agent pitcher.

## Dataset

Statcast is our main source of data for this project. Statcast is an MLB-run organization that records, stores, and compiles statistics from baseball games to a very detailed degree. Each baseball game returns several terabytes of data. While only some of this is made available to the public, Statcast does a great job of sharing a lot of their data and information. One of the sources they share their data with is FanGraphs, a popular baseball and sabermetrics website that has become one of the number one sources of anything related to baseball and baseball data. FanGraphs allows you to scrape their site for season-aggregate data, which is what we will be using for this project. This data was scraped for free using the PyBaseball package in Python. Because Statcast has only existed since mid-2015, only data since 2016 was scraped. Given that Tarik Skubal is a pitcher, we exclusively scraped pitcher data.

The data had 9,836 unique pitcher-seasons. The data is sparse, and has 548 features. Most of these features pertain to small nuances in the game, such as the exact movement in inches of each pitcher’s pitches or the angle of the bat the opposing hitter attacks the pitch with on average.

The variables we selected to use in the model (listed below) were based on our personal expertise in the subject. We wanted to include stats that would typically be presented in a season-aggregate setting which describe results and peripherals rather than smaller-scale details that might not describe success on their own. Included below are some indicators for the pitchers as well as the variables included in the first batch of models:

| Variable Type | Variable | Description |
|---|---|---|
| Identifier | PlayerName | Pitcher’s name |
| | Position | What position they play (In this case it’s pitcher for every row) |
| | Throws | What hand they pitch with |
| | Season | What season/year it is |
| Context | Age | How old the pitcher was/is |
| Result-based Metrics | ERA | Pitcher’s ERA |
| | FIP | Pitcher’s FIP |
| | WHIP | Pitcher’s WHIP |
| Rate Metrics | K% | Pitcher’s strikeout percentage |
| | BB% | Pitcher’s walk percentage |
| Valuation Metrics | WAR | Pitcher’s WAR |
| | Dollars | How many dollars a pitcher was worth in a given season |
| Velocity and Contact allowed | FBv | Fastball velocity |
| | Stuff+ | A grade describing the quality of a pitcher’s pitches |
| | Barrel% | Pitcher’s Barrel% |

## Methods

When creating the train and test sets, we were concerned about the model having an easier time overfitting if pitchers were in both the training sets and the test sets (i.e. Jacob DeGrom 2021 in the train set, Jacob DeGrom 2022 in the test set) because the model might be able to memorize pitcher profiles which would lead to a biased test set. To avoid this, the train test split was performed so that no pitcher would exist in both the training set and the test set.

We will create three models: a decision tree, gradient boosting regressor, and an elastic net. The reason an elastic net was used specifically is because we were worried about overfitting and because many of the feature inputs have multicollinearity, so the coefficient estimates will be biased if they are not properly regularized. The models use current-season data to predict the WAR value of a player’s next season. We will use RMSE as an evaluation metric because we are concerned with outliers in the data given the distribution. We will compare the models.

## Exploratory Data Analysis

### EDA 1 - Relationship between WAR and Dollars

![EDA 1 - Relationship between WAR and Dollars](figures/fig01_eda1_war_vs_dollars.png)

The first plot is to look at the relationship between WAR and dollars. WAR is perfectly linear with Dollars as Dollars is calculated directly from WAR. One will be the target variable while the other will have to be completely left out of the model as having one as a target and one as a feature could leak the answer to the model.

### EDA 2 - Distribution of WAR

![EDA 2 - Distribution of WAR](figures/fig02_eda2_war_distribution.png)

![EDA 2 - Distribution of Dollars](figures/fig03_eda2_dollars_distribution.png)

The next two plots look at the distributions of both WAR and Dollars. Given that both have a perfect linear relationship, they have the exact same distribution shape. Notice the median for WAR is 2.5 and Dollars is $20 million (2.5 x 8 = 20) reflecting the conversion between the two variables. Analyzing both distributions, they are right-skewed as there tends to be a few pitchers (such as Skubal) with a much higher value compared to the rest of the population.

### EDA 3 - Relationship between FIP and WAR

![EDA 3 - Relationship between FIP and WAR](figures/fig04_eda3_fip_vs_war.png)

This plot looks at the relationship between FIP and WAR. FIP looks at the quality of a pitcher without factoring the team’s defense. Lower FIP indicates a better performance. FIP is part of the calculation for WAR, but unlike converting WAR to Dollars, there are other variables (such as innings pitched and ballpark factors) which is why there is not a perfect relationship. Skubal’s FIP this year was 2.51, making him harder to predict as there are fewer pitchers with a FIP under 3.

### EDA 4 - Relationship between Age and WAR

![EDA 4 - Relationship between Age and WAR](figures/fig05_eda4_age_vs_war.png)

The fourth plot looks at a LOWESS curve for WAR and Age. Typically, aging curves follow an upside-down U-shaped pattern which is not the case here. Here there is more of a gradual decline as pitchers age. Our primary suspicion is survivorship bias as only a few older pitchers were effective enough to meet our filter of at least 130 innings pitched and start 25 games. Skubal will be 30 next season, so this is important to keep in mind when deciding the number of years.

### EDA 5 - Correlation and Heatmap

![EDA 5 - Correlation and Heatmap](figures/fig06_eda5_correlation_heatmap.png)

This plot is a correlation heatmap which allows us to see which variables have signal and which have some overlap. WAR has a strong negative correlation with ERA, FIP, and WHIP as the lower these values are, the better the pitcher tends to be. ERA, FIP, and WHIP all have a strong positive correlation with each other. This is something to keep in mind while modeling, especially when thinking about multicollinearity concerns.

### EDA 6 - WAR and Playing Time

![EDA 6 - WAR and Playing Time](figures/fig07_eda6_playing_time.png)

The plots above show how playing time in year t - 1 correlates with WAR in year t, so how playing time one year correlates with WAR in the next year. WAR is a counting stat, which in a baseball context means that a player accumulates more of it as they keep getting playing time throughout a season. A player who plays more will have more WAR. Playing time can be extremely uncertain from season to season because of variance in injuries and in player production, but previous season batters faced does have a moderate correlation to current season WAR. Previous season games played did not produce a meaningful correlation with WAR, but both variables were used in the model to test the predictive power of each.

## Baseline Model

We needed to create a baseline model so we can compare our models to it. Although RMSE is interpretable because it is in the same unit as the response variable, we have no idea if our model is performing well unless we have a reference point. To create this reference point, we took the mean of the response variable for all instances in the training set and used it for the baseline prediction for every instance of the test set. This way, the baseline just predicts the mean value for everybody, and we can see how our actual predictions deviate from what a model that knows no information would guess.

![Baseline Model](figures/fig08_baseline_model.png)

It can be seen above how the baseline model predicts upon the test set. Most of the data is centered from 0-2 WAR because this is the average value, so the model is not too far off here, but it does a bad job when it comes to better performing players. The test RMSE for the baseline is 1.593.

## Experiments

### Anomaly Detection

![Anomaly Detection](figures/fig09_anomaly_spearman.png)

Before we continued with our experiments with our modeling, we used three anomaly detection techniques to check for anomalies in our data and whether Skubal had any seasons that were considered an anomaly. The three techniques used were isolation forest, PCA reconstruction error, and Fast-MCD. Looking at the Spearman coefficients above, we noticed that isolation forest and Fast-MCD agree with each other more than PCA reconstruction error. The likely explanation for this is that isolation forest and Fast-MCD look at how far away a season sits from the bulk of the data whereas PCA reconstruction error looks at how well a season fits the usual pattern of the data.

**Anomaly Percentiles by Season**

| Season | Isolation Forest | PCA Reconstruction Error | Fast-MCD | Consensus |
|---|---|---|---|---|
| 2020 | 0.766 | 0.268 | 0.681 | 0.593 |
| 2021 | 0.732 | 0.851 | 0.687 | 0.812 |
| 2022 | 0.294 | 0.074 | 0.067 | 0.088 |
| 2023 | **0.965** | 0.686 | 0.777 | 0.868 |
| 2024 | **0.963** | 0.648 | 0.696 | 0.826 |
| 2025 | **0.991** | 0.872 | 0.948 | **0.971** |
| 2026 | 0.943 | 0.288 | 0.660 | 0.675 |

\*Percentile rankings are for the entire dataset, not season to season
\*Highlighted indicates at or above 0.95 percentile

To check if a season was an anomaly we took the weighted average of the three methods percentile rankings. If a season was above the 95th percentile for the consensus rankings, we considered it an outlier. Looking at Skubal, only his 2025 season was considered an anomaly according to the consensus percentile. Looking at isolation forest it considered his 2023-2025 seasons to all be anomalies with his 2026 season being very close as well. Due to the fact that Skubal has demonstrated the ability to have anomaly caliber seasons, we did not remove any of the anomalies from the data, allowing the model to learn from pitchers of high quality like Skubal.

### Model Creation and Comparison

Three different model types were created and compared: a decision tree regression, a gradient boosting regression, and an elastic net regression model. We chose the decision tree because of its simplicity and computational expense. If the problem is easily solvable with a simple model, creating a more in-depth and computationally expensive model will hurt more than it helps in the long run, so it is always worthwhile to try. The gradient boosting regressor has a similar tree-based structure, but combines trees in a way where the output residuals of one tree are passed as inputs to the next, gradually reducing residuals over a potential huge number of trees. This model type is known for being accurate, computationally expensive, and sensitive to hyperparameters, and will likely be more accurate compared to the decision tree. Going in, we expected that we were going to have to weigh the computational edge of the decision tree with the predictive edge of the gradient boosting regressor. The third model type we tried was an elastic net regression model, which does not have a tree-based structure and instead is a linear model with built in regularization methods. We chose this model because elastic net regression reduces overfitting which we are worried about given how our sample size dwindles as we project further into the future and because we have many collinear variables which regularization handles well as it shrinks coefficients that provide similar information.

We also tried three different feature sets. In an industry setting it is common practice to carefully select features that are not collinear so that the model output is interpretable and stakeholders can understand why predictions are being made. Because of this, the first feature set we created included carefully selected features based on our expert domain knowledge. This first feature set is defined in the table in the “Dataset” section of this paper. We also wanted to consider a much larger feature set as the models we chose are equipped to handle a large amount of features. A second feature set was created using 64 features detailing a pitcher’s performance, many of which describe similar information. These 64 features were selected using our expert domain knowledge with less selectivity than the first feature set. The third feature set was created using principal component analysis on the second feature set. 95% variance was achieved after 25 principal components, so 25 features made up the third feature set. We were able to cut the number of features by more than half while maintaining 95% of the variance in these features, which will hopefully perform similarly to the second feature set while improving computational expense, especially for the elastic net regression which is not tree-based and is computationally impacted more by the number of features used.

![PCA on Expanded Feature Set](figures/fig10_pca_expanded_feature_set.png)

The hyperparameters for all three models were also tuned. The following section details how the hyperparameters were tuned, using the selective feature set as the example. For the decision tree, max depth, minimum leaf samples, maximum features, and cost complexity pruning were all tuned. The model preferred a max depth of 4, a max feature ratio of 0.5, a minimum samples per leaf of 50, and a ccp alpha of 0. The ccp alpha of 0 indicates that the tree did not overfit to the extent to which the model could have benefitted from post cost complexity pruning. For the gradient boosting regressor, a random grid search was performed, testing 100 combinations of hyperparameters. The results for the top 15 combinations can be seen in the table below:

![Gradient boosting regressor: top 15 hyperparameter combinations](figures/fig11_gbr_top15_hyperparameters.png)

The CV RMSE Mean only varies by 0.008 from the best combination to the 15th best combination, suggesting that the benefit of more tuning can only increase the model marginally. The leading combination had a very low learning rate which can lead to overfitting, which was an important check later in the analysis. Otherwise, the hyperparameters chosen were typical.

To tune the elastic net regression, a grid search was performed on a grid of 1,040 candidates. Alpha, l1 ratio, and selection method (random or cyclic) were the hyperparameters which were tuned. The hyperparameters that yielded the best cross validation RMSE were an alpha of about 0.005, an l1 ratio of 0.95 and cyclic selection method.

![Elastic net tuning](figures/fig12_elastic_net_tuning.png)

Although in this graph it is difficult to tell which l1 ratio is being selected, it can be seen that regardless of the selection the RMSE starts to rise at around an alpha of 0.01. Because the RMSE only begins to rise at this point, choosing the l1 ratio provides only marginal optimization.

![Elastic net regularization](figures/fig13_elastic_net_regularization.png)

It can also be seen how the selected alpha value impacts the regularization. Holding l1 ratio constant, the alpha value which minimizes RMSE for the selective feature set is about 0.005. Some of the variables are regularized to near-zero, particularly ERA and Barrel%, which are collinear with some of the other performance metrics like FIP. FIP was also regularized heavily, but still had a strong coefficient relative to many of the other variables.

These methods of hyperparameter tuning were completed for each model for each of the three feature sets — large, selective, and PCA — so that the optimal model and feature set could be determined. The results can be seen in the chart below:

![Results by model and feature set](figures/fig14_model_feature_set_results.png)

All three feature sets performed worse than the baseline for the decision tree model. This model was created as a simple potential alternative to the gradient boosting regressor, and now that it has been proven to not be complex enough to capture the trends in the data, it will no longer be considered. The gradient boosting regressor and elastic net performed very similarly, with the gradient boosting regressor model only outperforming the elastic net by 0.002 test RMSE. For each of these models, the three feature sets also performed similarly, with the selective feature set performing the best and the PCA altered feature set performing the worst. The difference between the selective and PCA altered feature sets’ performances was less pronounced for the gradient boosting regressor model, which makes sense because gradient boosting regression is not as sensitive to the number of features as it selects a random sample of features with every new tree. The fact that which features set was used did not make a large difference in performance points to the conclusion that the information carried within the 14 originally selected variables is more than adequate to create the model and that the additional features carry much of the same information already present in the original 14. We decided to use the original selective feature set for the remainder of the analysis as it performed the best with the least computational expense.

The final decision was to select either elastic net or gradient boosting regression to use for the remainder of the analysis. Gradient boosting regression did perform better, so an initial look may suggest that it should be the selected model, but a few other factors were taken into account before the final model selection was made.

![Train vs Test RMSE by Model](figures/fig15_train_vs_test_rmse.png)

First, we wanted to look at how the models overfit. Although test RMSE is the RMSE on new data, we wanted to prioritize a model that proved to capture trends and generalizations within the data rather than memorize the data. Both of the tree-based models had sizable differences between their train and test RMSE, with the gradient boosting regressor having a difference of about 0.15. On the contrary, the elastic net model had a much lower difference of only about 0.04. This suggests that the tree-based models including the gradient boosting regressor had more overfitting issues than the elastic net and memorized the data to a larger degree.

Computational expense and runtime was also an important factor when choosing which model to use because more than one model would have to be created. So far, all our testing was completed using data from one season to predict the WAR of the next season. Eventually, models will need to be created projecting two seasons into the future, three seasons into the future, four seasons, etc. Each one of these models needs to be tuned and fit, so computational expense is important. The gradient boosting regressor model took about 45 minutes to train and fit while the elastic net took about two minutes. Since we have to run many of these models, we took computational expense seriously, and with the gradient boosting regressor model showing more evidence of overfitting as well as being much more expensive, we decided that the 0.002 edge in RMSE did not outweigh the other pros of the elastic net model. We decided to use elastic net models for the remainder of the analysis.

Even though the elastic net regression performed the most ideally for the first batch of models which predict one year ahead, this does not necessarily mean that they will perform the best for the models that need to predict multiple years into the future. However, we decided to use elastic net regression for all the remaining models. This ensures consistency in our analysis, dramatically reduces the computational cost, and will reduce the risk of overfitting which progressively increases due to dwindling sample sizes as projections advance further into the future. The hyperparameters (alpha and l1_ratio) were tuned for each elastic net model. For the alpha value, we tuned each model over 30 log-spaced values from 0.00001 to 100. For the l1_ratio, we chose 13 values ranging from 0.05 to 1. This gave us 390 combinations per horizon, each scored by 5-fold cross-validation RMSE with folds being grouped by pitcher using the training rows only. The hyperparameters with the lowest cross-validated RMSE were selected for each horizon and are displayed in the table below.

![Elastic Net Tuning Results by Forecast Horizon](figures/fig16_elastic_net_tuning_by_horizon.png)

## Best Model

![Elastic Net vs. Baseline Error by Forecast Horizon](figures/fig17_elastic_net_vs_baseline_by_horizon.png)

The elastic net initially yields good results compared to the baseline model. From years 1-8, the elastic net has a lower CV RMSE compared to the baseline (and ties on year 9). However, the elastic net has a lower test RMSE from years 1-7 (higher in year 8 and tied in year 9), and similarly to the CV RMSE, this gap shrinks as the forecast horizon increases.

| Years Out | Train Rows | Test Rows |
|---|---|---|
| 1 | 1791 | 462 |
| 2 | 1331 | 344 |
| 3 | 973 | 242 |
| 4 | 704 | 169 |
| 5 | 502 | 111 |
| 6 | 352 | 78 |
| 7 | 243 | 55 |
| 8 | 153 | 39 |
| 9 | 83 | 24 |

The primary reasons for this are the diminishing number of samples and greater uncertainty present in projecting further into the future. When projecting one year out, there were 1,791 training samples and 462 test samples whereas when projecting nine years out, there were 83 training samples and 24 test samples. This is due to the fact that as the time horizon increases, the number of seasons that meet that horizon requirement decreases. That coupled with the fact that there is more uncertainty in a prediction nine years into the future as opposed to one makes it difficult to get a strong prediction for longer time horizons.

![Elastic Net Value Over Baseline by Forecast Horizon](figures/fig18_value_over_baseline.png)

Overall, the results of the model were satisfactory, and were especially impressive when projecting one to three years into the future. Because these projections are being created in order to offer players fair contracts and we know that one WAR is equivalent to roughly $8 million, it makes sense to view the model results in terms of how much money our projection would save over the baseline. For one-year projections, the elastic net's error is 0.289 WAR smaller than the baseline's, which works out to about $2.31 million less error in how we value each pitcher. For two and three year projections, the elastic net saves us over $1 million. After this, the monetary benefit of our model diminishes steadily until our model eventually performs worse than the baseline in year 8.

## Discussion

Three unique model types and three unique feature sets were tuned, trained, and tested as part of this analysis. An elastic net regression model with a limited feature set was chosen, beating out gradient boosting regression and decision tree regression models and models with many more features. From a modeling perspective, this might be surprising. Tree-based models are much better equipped to handle complex interactions which are extremely common when working with real-life data. Gradient boosting regressor models in particular are known for their predictive power, so the fact that the elastic net regression model performed about equally to the gradient boosting regressor was jarring at first, but makes more sense if you view the problem in a baseball context. Baseball statisticians create metrics designed to describe how many runs a player is able to create or prevent, so many of the stats that exist attempt to describe the exact same information. For example, FIP and ERA are two different metrics expressed in the same units that attempt to describe how many runs a pitcher is responsible for over nine innings. They are not only collinear but they directly attempt to answer the same question. When features are this redundant, a tree-based model like a gradient boosting regressor picks one of them to split on at a time, so extra features add little new information. An elastic net is built for this situation as its penalty spreads weight across correlated predictors, producing stable estimates from overlapping information.

The fact that adding more features to the data made the models perform worse also might be surprising from a machine learning perspective. The gradient boosting regressor and elastic net models are both equipped to specifically handle many variables, as both models have built in regularization and gradient boosting regressors look at random subsets of features at a time. It was initially surprising that adding in more features would decrease the performance of the model, because even if these features shared most of the same information they would still provide marginal benefit. Again, looking at the problem from a baseball context can explain some of this. In the baseball industry, simpler models are usually favored over complex models. This is mostly due to the higher interpretability of simple models, but it is also because many baseball statistics are noisy, even at the season level, and are descriptive rather than predictive. The smaller and more selective feature set had all the variables that are typically viewed as being more predictive — peripherals that are more explanatory of a player’s talent than his results. When that feature set was expanded to metrics like runs batted in allowed or home runs allowed, it is likely that more noise was introduced than marginal benefit, and the cost associated with adding many noisy features outweighed the gain from whatever information those features may have held.

![Elastic net coefficients (one year out)](figures/fig19_coefficients.png)

It is also important that the coefficient results from the model make sense. In the baseball industry, model interpretability is emphasized because people that have no data science or statistical background like coaches, players, and in this case the Cubs ownership group needs to be able to use the output to their benefit. Another benefit of the elastic net regression compared to tree-based models is that it is not a black box model, meaning the model returns direct coefficient outputs for each input feature. The coefficient results for the elastic net model projecting one year into the future can be seen in the bar graph above. The most impactful coefficient values were WAR, K% and stuff, with a handful of other coefficients being moderately impactful. These results make sense, as WAR has strong year-to-year correlation and K% and stuff are known to be predictive of future success rather than descriptive of past results. Two of the features were completely regularized and had final coefficient values of 0 — games started and ERA. This makes sense, as it was discovered before that games started had no real association with next-season WAR and because much of the information captured by ERA is explained by FIP as well as they are statistics that aim to measure the same thing. Overall, these coefficient estimates make sense in a baseball context and we feel as if we would have no trouble getting buy-in on these models from the Cub’s ownership group.

Now that we have our models, we need to use the predictions to offer Skubal a fair contract, or to decide to refrain from offering Skubal a contract. The timing of this project has made this interesting because between the start and conclusion of this project, Tarik Skubal signed a nine-year contract with the New York Mets where he will make $450 million for an average annual value of $50 million. We will explain what we would give Skubal if we had no knowledge of this deal and then comment on if Skubal would have taken the deal or not in real life now that we know what he ultimately signed for.

Skubal is currently 30 years old and is not likely to sign a deal under nine years long, being a star player who can achieve such a contract. Players want to play and be paid as long as they can, and it is common for players to sign until they are about to turn 40 years old and then re-evaluate at 40. Nine years is also the maximum length we can offer a contract in this analysis because we did not have enough data to create a model that could predict ten years into the future. Due to these factors we decided to offer Skubal a nine year contract.

![Skubal's Projected Annual Value by Year](figures/fig20_skubal_projection.png)

As mentioned in the related works section, players typically sign for $8 million per WAR and star players typically see a 40% premium, raising value to $11.2 million per WAR. Using our model’s predictions, we as the Chicago Cubs would be willing to offer Skubal the following two contracts:

- $8 million per WAR: 9 years | $157 mil
- $11.2 mil per WAR: 9 years | $219.8 mil

Both projections fall well below what Skubal received in real life. There are a few plausible reasons for this gap which will be discussed in the next section. The certain thing however is that we as the Cubs should offer Skubal the premium contract, as getting Skubal for $220 million dollars would be appropriate value according to our model, and the result is not so unrealistically high that we would recommend not to offer a contract. It is also certain that Skubal would not accept this contract because he got about $230 million more from the New York Mets in real life. This difference seems dramatic, but the New York Mets have the highest payroll in the MLB and their owner Steve Cohen is known for doing whatever it takes to acquire star players, even if it means significantly overpaying. The Chicago Cubs do not have these financial liberties and cannot afford to take on the risk associated with overpaying for one player. The Cubs are better off spending the $450 million on multiple players this offseason, and we recommend following our model’s guidance and not offering over $220 million dollars.

## Limitations

There are several limitations in this analysis, mainly being details that we did not incorporate into our modeling process or were unable to do so. Bayesian hierarchical models are the industry standard for MLB team projection systems due to their predictiveness, interpretability, partial pooling of sample sizes, and the ability to create interacted smooth curves throughout time with random effects in a hierarchical structure. This model type was not covered within the scope of this course, meaning we had to create many models rather than just one model, and without being able to partially pool estimates the sample size dwindled as projections extended further into the future. Deep learning models could have also been used in place of the models we attempted as they can return multiple outputs and are known for their predictive power. Unfortunately, deep learning was covered too late in the course to be considered for our analysis.

In addition to limitations with model types, there are several real world variables that were impossible to include into our model. The MLB and the MLB player’s union are currently engaged in a labor dispute and MLB locked out the players on December 1st. This means that as of December 1st, free-agent players are unable to sign with a team until a new CBA agreement has been reached and the lockout ends. This created a “free-agency deadline” of sorts, where teams and players rushed to establish contracts. When the labor dispute in 2021 caused the same deadline, teams were desperate to sign players and hindsight shows that teams ended up dramatically overpaying for talent. If history repeats itself, the players at this deadline, including Tarik Skubal, would have been offered contracts of heightened value. It is also possible that rumors of an incoming salary cap caused teams to overspend before the implementation of the cap so that those contracts would get grandfathered in. The effects of the labor dispute may have contributed to Tarik Skubal’s record-breaking contract with the Mets being possible.

Apart from the impact of the labor dispute, there are other business related effects that our models cannot account for. Two teams can simply get into a bidding war which would drive up the contract a player receives well past his perceived value. The Mets and Blue Jays (the two teams that bid for Skubal in real life) have ownership groups with financial resources far greater than many teams and have also shown a willingness to go above and beyond reasonable contract numbers in order to field a championship caliber team. These teams going back and forth slowly drives up Skubal’s value, and is market competition that we cannot account for with public data. Finally, Tarik Skubal’s agent could have played a huge role in the contract he signed. As previously mentioned, Skubal’s agent, Scott Boras, is famous for landing his clients massive and record-breaking contracts. It is very possible that teams had to offer Skubal more money than they thought he was truly worth simply just because he is represented by Scott Boras. We did not have player agency data and were not able to incorporate it in our model.

Another limitation — and perhaps the most influential limitation on the results of this project — was the lack of data that corresponded with Skubal. Only a few players every year accumulate high WAR values every season. Because these are outlier values, the model is less able to learn the generalizations that contribute to these high WAR seasons. This especially becomes a problem as we began to make models for years into the future and our sample size dwindled. Of course, Skubal is one of these outlier players, so the models had difficulty projecting his value into the future and were much too conservative in its predictions, leading to contract estimates that were significantly lower than what Skubal received in real life.

## Problems/Challenges

We encountered several challenges in our analysis but were able to work through them through trial and error. The first problem we encountered was the shrinking of estimates towards the mean. Our initial models failed to predict high values (above 4.0 WAR) for any player regardless of their talent and performance metrics. While we are not necessarily concerned with more conservative estimates as this reduces risk, this aspect of our initial predictions was simply unrealistic. We realized that our initial approach of using only performance metrics, while logically sound, did not account for the fact that WAR is a counting stat that is accumulated as a player plays more games. In our second batch of models we included metrics relating to playing time and the results looked much more realistic.

Another challenge we faced was projecting multiple seasons into the future. Initially we had wanted to create one model that could predict values for any amount of time into the future using the number of years as a feature. We soon realized that in order to do this, we would need to include performance metrics for a player’s entire career as inputs and that the model may have a very hard time learning which features actually matter. We also realized that because our training data only extends back to 2016, the first few years of data would be unusable as there would be no previous data to use as model inputs. Eventually, we settled on the multi-model framework because we realized that we could do a majority of the model structure testing on the first model using the entire dataset. Although our method was not perfect and struggled with projecting 7+ years into the future, we feel we did the best with what we had.

## Future Work

Even after tuning, our model’s advantage over the baseline shrank to almost nothing across longer time horizons. While the shrinking advantage is expected, our first fix would be to extend our model’s advantage at longer time horizons. This would most likely lead to us attempting other models such as Bayesian hierarchical or deep learning models which may be better suited for our problem. In addition, Skubal is a top-end pitcher with our model pulling his predictions closer to the average which in part led to our valuation being dramatically lower than his real-life contract. Testing approaches that can more accurately measure outlier performances such as weighting them more heavily or building a separate model for these outlier pitchers would also be a logical next step in strengthening our projections.

[^1]: Clemens, “What are Teams Paying For A Win In Free Agency? 2026 Edition”
[^2]: Clemens, “What are Teams Paying For A Win In Free Agency? 2026 Edition”
[^3]: Slowinski, “Aging Curve”
[^4]: Clemens, “What are Teams Paying For A Win In Free Agency? 2026 Edition”
[^5]: Slowinski, “Aging Curve”
[^6]: OKennedy, “How much will it take to sign Tarik Skubal?”
[^7]: OKennedy, “How much will it take to sign Tarik Skubal?”
