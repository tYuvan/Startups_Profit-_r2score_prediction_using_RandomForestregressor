This topic examines how adjusting the criterion, n_estimators, and random_state parameters in RandomForestRegressor affects startup profit prediction accuracy.
The criterion (such as “squared_error” or “absolute_error”) determines how each tree measures split quality, influencing model performance.
n_estimators, the number of trees in the forest, plays a key role in improving stability and boosting the R² score.
The random_state parameter ensures reproducibility while also influencing how trees are built, affecting prediction consistency.
By experimenting with these three parameters, the goal is to identify the best configuration that yields the highest R² score for profit prediction.
