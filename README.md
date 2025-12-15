Exploratory data analysis (EDA) was conducted on historical renewable energy generation datasets, with a specific focus on onshore wind and solar power production across Austria (AT) and Germany (DE). The analysis leveraged region-specific and grid-operator-level generation data to capture spatial and operational variations in energy output.

The selected features represent actual energy generation values reported by major transmission system operators, along with standardized generation profiles used for comparative analysis. Key features included:

 Wind Energy Features

AT_wind_onshore_generation_actual

DE_transnetbw_wind_onshore_generation_actual

DE_tennet_wind_onshore_generation_actual

DE_amprion_wind_onshore_generation_actual

DE_50hertz_wind_onshore_generation_actual

DE_wind_profile

These features enabled detailed analysis of onshore wind power variability, regional generation patterns, and operator-specific contributions to total wind energy production.

 Solar Energy Features

AT_solar_generation_actual

DE_transnetbw_solar_generation_actual

DE_tennet_solar_generation_actual

DE_amprion_solar_generation_actual

DE_50hertz_solar_generation_actual

DE_solar_profile

Solar generation features were used to study irradiance-driven production trends, daily and seasonal fluctuations, and differences in solar output across transmission regions.

 Data Analysis & Insights

Using these features, correlation analysis and time-series visualizations were performed to identify relationships between generation profiles and actual energy output. The analysis revealed clear seasonal patterns, regional dependencies, and nonlinear relationships in both wind and solar generation, highlighting the importance of ensemble learning approaches for accurate forecasting.

 Forecasting & Model Evaluation

The engineered feature set was used to train ensemble regression models including Random Forest, Gradient Boosting, XGBoost, and LightGBM to forecast renewable energy production. Model performance was evaluated using RMSE and MAE, with time-based train–test splitting to ensure realistic forecasting scenarios and prevent data leakage.

 Key Impact

The feature-driven modeling approach enabled accurate prediction of renewable energy output across multiple regions, supporting better energy planning, grid stability analysis, and supply optimization.
