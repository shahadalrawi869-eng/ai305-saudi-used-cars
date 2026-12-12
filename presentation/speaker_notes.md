# AI305 final presentation: speaker notes

**Format:** 10 minutes of talk (10 slides, about 1 minute each), then 10 minutes of questions.
**File:** open `presentation/AI305_Presentation.html` in Edge or Chrome. Press **F** for fullscreen. Use **← / →**, space or a click to move. Press **A** to jump to the appendix and **A** again to come back.

**Before the talk (live demo on slide 9):** start Docker Desktop, then run:

```powershell
docker start car-api
```

If the container does not exist yet, run `docker run -d --name car-api -p 5000:5000 ai305-car-api`. Check it with `curl.exe http://localhost:5000/health`. If the API is not reachable, slide 9 says so and shows our saved real results instead.

**Suggested presenters** (by who did each task; change it if you like):

| Slides | Presenter | Task they did |
|---|---|---|
| 1 | Zwabida Khairy | – (opening) |
| 2–4 | Zean Adnan Abuouf | Task 1: exploration + cleaning |
| 5–6 | Reema Mostafa | Task 2: regression |
| 7–8 | Shahad Ghazi Alrawi | Task 3: classification |
| 9–10 | Zwabida Khairy | Task 4: deployment + closing |

---

## Slide 1: Title (Zwabida, ~30 s)
- Introduce the team and the course (AI305, Lab LB04, instructor Zainab Abdulhadi).
- One sentence: "We used machine learning on real Saudi used-car ads to predict a car's price and to classify its equipment level and origin."
- Hand over to Zean.

## Slide 2: Problem and data (Zean, ~1 min)
- Three targets: **Price** (regression), **Options** (Full / Semi Full / Standard) and **Origin** (Saudi / Gulf Arabic / Other), both classification.
- Data: **8,248** listings from syarah.com (Kaggle), 13 useful columns (Make, Type, Year, Engine_Size, Mileage, …).
- After cleaning: **8,179** rows, split into **6,543** train and **1,636** test.
- The yellow chips are the three targets.

## Slide 3: What exploration told us (Zean, ~1 min)
- Price is **right-skewed** (skewness 3.56): median 57,000 SAR but mean 77,681. A few very expensive cars pull the mean up.
- **31.97 %** of listings have Price = 0. Almost all of them (2,091 of 2,092) are "negotiable", so 0 means "no price shown", not a free car.
- **Engine_Size is missing in 27.98 %** of training rows. Every other column is at most 1.33 %.
- For price, Engine_Size (0.443), Year (0.433) and Mileage (−0.261) matter most. For Options: Type, Engine_Size and Make. For Origin every feature is weak, so we expected that task to be hard.

## Slide 4: Our key data decisions (Zean, ~1 min)
- Read the table as **decision → reason**. The most important row is the first: we removed **20 exact + 49 same-car duplicates before the split**. Otherwise the same car could be in train and test (leakage). Before the fix 19 test rows had a copy in train; now there are **0**.
- We split first, and all preprocessing is inside pipelines fitted **only on training data**.
- Price = 0: removed for regression (it is not a real price), but kept for classification as "price hidden" + an indicator, so we keep 31 % of the rows.
- Price is predicted on a **log scale** (skewness 3.59 → 0.07); errors are reported back in SAR.
- Hand over to Reema.

## Slide 5: Price prediction results (Reema, ~1 min)
- Five models, each tuned with 5-fold GridSearchCV (scoring = MAE), and tested once on **1,122** test cars.
- **SVR wins:** MAE **15,062 SAR**, R² 0.745. It was also the best in cross-validation (13,811), so the choice is not luck on one test set.
- - In simple words: on average, our price guess is about 15,000 SAR away from the real price.
- MLP is close (its R² 0.749 is even a bit higher, but its MAE is about 1,000 SAR worse). We chose by MAE, the metric we set before testing.
- Why MAE and not R²: MAE is in SAR, so it is easy to understand, and it was our scoring metric in GridSearchCV.
- Decision Tree **overfits**: train MAE 3,243 vs. test 24,384. Linear regression underfits (17,200 → 18,621).
- Possible question: "Why not use the Decision Tree?"  it memorized the training data, so its test error was much higher.

## Slide 6: Tuning and where it fails (Reema, ~1 min)
- The C parameter controls how closely SVR fits the data. **C = 0.1** underfits (18,960), **C = 1** is the sweet spot (13,811), **C = 10** starts to overfit (14,629). We extended the grid one step past the edges to check that the best value was not at the border.
-In simple words: small C = the model is too simple, large C = it memorizes the training data.
- Errors: 14 of the 15 worst predictions were **too low**, mostly rare luxury cars with few training examples.
- A Mercedes G at 1,150,000 SAR is above every training price (max 850,000); the model predicted 405,970. Models cannot extrapolate beyond what they saw.
- Best between 30k and 200k SAR (median error 9–10 %). Hand over to Shahad.
- Possible question: "How can we fix the luxury car errors?" Answer: collect more luxury car data, or train a separate model for high prices.

## Slide 7: Classification: Options (Shahad, ~1 min)
- Since the classes are imbalanced, we used class_weight = "balanced" for Logistic Regression, Decision Tree, Random Forest and SVM, and RandomOverSampler for MLP. Oversampling was applied only within the training folds to prevent data leakage.
- We selected models using macro F1 with stratified 5-fold cross-validation. Macro F1 gives equal importance to every class, regardless of its frequency.
- Random Forest achieved 60.1% accuracy and a macro F1 of 0.585, compared with the majority-class baseline of 40.1% accuracy and 0.191 macro F1.
- Semi Full was the hardest class to classify, with only 41.7% correctly recognised. This may be due to overlapping equipment features and inconsistent seller descriptions.

## Slide 8: Origin: the accuracy trap (Shahad, ~1 min)
- Predicting every car as Saudi achieves 73.4% accuracy but fails to identify imported cars, resulting in a macro F1 of 0.28.
- Random Forest achieved 75.1% accuracy and a macro F1 of 0.60, while correctly identifying approximately half of the imported cars.
- Although accuracy increased by only 1.7 percentage points, macro F1 improved substantially. This demonstrates why accuracy alone is insufficient for imbalanced classification problems.
- Random Forest performed best for both classification targets in testing and cross-validation. It captures nonlinear interactions between features, while averaging predictions across 300 trees helps reduce variance.
- Hand over to Zwabida.

## Slide 9: Deployment (Zwabida, ~1.5 min including the demo)
- The best pipelines (SVR for price, Random Forest for Options) are saved with joblib and served by a **Flask API** (gunicorn, 2 workers) inside a **Docker** container (python:3.13-slim, non-root user).
- Two routes: `POST /predict_price` and `POST /predict_options`, plus `GET /health`. Bad input (a missing field, a wrong type, a negative number) returns **HTTP 400** with a clear message.
- scikit-learn is pinned to **1.9.1**, the same version used for training, so the saved models load correctly.
- **Demo:** the form is already filled with a 2012 Chevrolet Tahoe → **51,315 SAR** (the same value as in the notebook). Change something live, e.g. Year 2012 → 2020, and press **Predict**.

## Slide 10: Conclusions (Zwabida, ~45 s)
- Price: SVR, MAE 15,062 SAR. Options: macro F1 0.585 (baseline 0.191). Origin stays hard (0.597): the listing does not contain the car's import history.
- Limitations: some data errors are left (mileage typed in thousands, impossible engine sizes), rare luxury cars, one train/test split, small grids.
- "Thank you, questions?" (the car drives off).

---

## Likely questions (answer, then the appendix slide to show)

1. **Why did you remove duplicates before splitting and not after?** If a car is in both train and test, the model is tested on a car it has already seen, so the score is too optimistic. Removing them after the split would be too late. → **A9**
2. **Why not just drop all rows with Price = 0?** For regression we do: 0 is not a price. For classification the price is only an input, and dropping 31 % of the rows would waste data. Instead we set it to missing and add a "price hidden" indicator. → **A7**
3. **Why predict log(Price)?** Price is very skewed (3.59). On the log scale (0.07) errors are relative, so expensive cars do not dominate training. We convert back, and all metrics are in SAR. → **A1**
4. **Why choose SVR when MLP has a higher R²?** We fixed MAE as the main metric before looking at the test set. SVR has the lower MAE on test (15,062 vs 16,036) *and* in CV (13,811 vs 15,754). The R² difference (0.004) is tiny. → **A1**
5. **How do you know your grid was big enough?** For SVR the first best value was at the edge of the grid, so we extended C and ε one step further; the best stayed at C = 1, ε = 0.05. → **A2**
6. **What is the difference between MAE and RMSE here?** MAE is the average error in SAR. RMSE squares the errors, so a few big misses on luxury cars make it much larger (39,421 vs 15,062). → **A1**
7. **How do you show overfitting?** Compare train MAE with test MAE: the Decision Tree has 3,243 on train but 24,384 on test (high variance); Linear is bad on both (high bias). → **A1**
8. **Why is accuracy not enough for Origin?** 75 % of cars are Saudi. Always answering "Saudi" gives 73.4 % accuracy but finds no imported car (macro F1 0.28). → **A4**
9. **What does class_weight = "balanced" actually do?** Each class gets weight n / (classes × class size), so one Gulf Arabic car counts 2.75 and one Saudi car 0.44 in the loss. → **A10**
10. **Doesn't oversampling cause leakage?** It is inside an imbalanced-learn pipeline, so it only runs during fit, on the training folds; validation folds and the test set keep the real proportions. One caveat: the MLP's internal early-stopping split can contain copies, which only affects when training stops, not CV or test scores. → **A10**
11. **Which features matter most?** For price: Year (0.359) and Engine_Size (0.233), then Make and Type. (Impurity importance favours numeric features, so we also checked the correlations.) → **A6**
12. **Why is Semi Full so hard?** It is the middle class: 150 Semi Full cars were predicted Full and 118 Standard. The label is chosen by the seller, so it is not consistent. → **A5**
13. **How did you handle missing values?** Numbers: median + a missing indicator; categories: "Unknown". All inside the pipeline, fitted on train only. Engine_Size is missing in 27.98 %. → **A8**
14. **Why 5,000 SAR and 1,000,000 km as limits?** Prices under 5,000 belong to recent cars (median year 2019), so they are installment amounts, not prices. Mileage above 1,000,000 km is impossible (e.g. 20,000,000 km). We chose the limits on training data only. → **A7**
15. **How do you know the Docker API gives the same results as the notebook?** The test script sends the same example and gets 51,315 SAR, exactly as in the notebook; the same pinned scikit-learn version is used. → **A11**, **A12**
16. **What if a user sends a car model the API has never seen?** The pipeline's OneHotEncoder uses `handle_unknown="infrequent_if_exist"`: an unseen model is treated like the rare models grouped by min_frequency = 10. The API still answers and adds a warning; a wrong type or a missing field returns HTTP 400. → **A11**
