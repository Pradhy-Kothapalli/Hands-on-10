# Handson-L10-Spark-Streaming-MachineLearning-MLlib

## Task 4

### Part 1 (TODOs)

- Cast `distance_km` and `fare_amount` to `DoubleType`
- Created a `VectorAssembler` to combine `distance_km` into a `features` column
- Transformed the dataset using the assembler
- Created a `LinearRegression` model with `features` and `fare_amount`
- Trained the model using `.fit()`
- Saved the model using `.write().save()`

---

### Part 2 (TODOs)

- Loaded the trained model using `LinearRegressionModel.load()`
- Created another `VectorAssembler` for streaming data
- Transformed streaming data into `features`
- Used `model.transform()` to generate predictions
- Calculated deviation using absolute difference between actual and predicted fare

---

## Task 5

### Part 1 (TODOs)

- Aggregated data into 5-minute windows using `groupBy(window(...))`
- Calculated average fare using `avg()`
- Extracted `hour_of_day` and `minute_of_hour` from `window.start`
- Created a `VectorAssembler` using these time-based features
- Transformed the dataset into features
- Created and trained a `LinearRegression` model using `avg_fare`
- Saved the model

---

### Part 2 (TODOs)

- Applied 5-minute sliding window (slide every 1 minute) on streaming data
- Calculated average fare per window
- Extracted `hour_of_day` and `minute_of_hour` again
- Created a `VectorAssembler` for streaming features
- Loaded the trained model
- Used `model.transform()` to predict average fare trends

---

## Results

- Task 4 produced real-time predictions in batches (Batch 0, Batch 1, etc.) as new data was streamed. Each batch displayed multiple rows with `trip_id`, `distance_km`, actual `fare_amount`, predicted fare, and deviation. The predictions updated continuously, and the deviation values showed varying accuracy across different trips.
+------------------------------------+---------+-----------+-----------+-----------------+-----------------+
|trip_id                             |driver_id|distance_km|fare_amount|predicted_fare   |deviation        |
+------------------------------------+---------+-----------+-----------+-----------------+-----------------+
|2a850c13-8ea4-4fd5-9954-8de6f19829f0|43       |15.08      |99.16      |94.44257714462272|4.717422855377279|
|5507c73e-7101-4bc5-a30d-75ea15f7e63f|74       |42.19      |149.07     |87.77855812775535|61.29144187224465|
|2f021a50-5c11-490d-a129-c4e5cd6f2400|15       |41.28      |53.92      |88.00224891732927|34.08224891732927|
+------------------------------------+---------+-----------+-----------+-----------------+-----------------+

- Task 5 also produced output in batches, but based on 5-minute windows sliding every 1 minute. Each batch showed `window_start`, `window_end`, `avg_fare`, and `predicted_next_avg_fare`. As new data arrived, the windows shifted and new predictions were generated.
+-------------------+-------------------+-----------------+-----------------------+
|window_start       |window_end         |avg_fare         |predicted_next_avg_fare|
+-------------------+-------------------+-----------------+-----------------------+
|2026-04-01 03:28:00|2026-04-01 03:33:00|74.09180790960451|92.39431034482759      |
|2026-04-01 03:27:00|2026-04-01 03:32:00|70.97521367521368|92.39431034482759      |
+-------------------+-------------------+-----------------+-----------------------+

- Both tasks ran continuously and printed results to the console in real time without errors. The streaming pipelines processed incoming data correctly and updated outputs for each micro-batch.

- While the system worked as expected, the predictions were sometimes off due to limited features and a small dataset, which affected model accuracy.