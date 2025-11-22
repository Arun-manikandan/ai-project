Humanized Project Summary
In this project, the main idea is to take a problem that happens a lot in real life:
time-series data that isn’t recorded at regular intervals—for example, medical readings taken at random times, sensor failures, or missing entries.
Since most forecasting models expect neat, regular data, the challenge is to see whether a modern deep learning model like N-BEATS can handle this messy, irregular data better than traditional methods.

What the Project Does
1. Create a Fake Real-World Dataset
First, we generate our own time-series data that:


Has gaps and uneven time intervals,


Includes trend and seasonal patterns (like gradual growth + repeating cycles).


This lets us simulate what real-world data often looks like—imperfect and irregular.
2. Build the N-BEATS Model
Next, we implement the N-BEATS deep learning architecture using PyTorch or TensorFlow.
Because the data is irregular, we include information like:


How much time has passed since the last data point.


This helps the model understand timing instead of assuming everything is evenly spaced.
3. Train and Tune the Model
We train the model, test different settings (like window size and depth), and measure how well it predicts future values using metrics such as MAE, MAPE, or RMSE.
4. Compare with a Traditional Model
To make the results meaningful, we also build a classic forecasting model (like SARIMA or Prophet).
Since these models prefer regular data, we clean or fill in missing points before using them.


