# Predicting NBA shot outcomes

How much does knowing the nearest defender’s distance help predict a made shot? In held-out games, adding defender distance raised ROC-AUC from **0.626 to 0.672 for shots within five feet**. Beyond 22 feet, the gain was just **0.003**. The value of the tracking data depended on where the shot was taken.

## Data and approach

The NBA Shot Logs dataset contains 128,069 field-goal attempts from the 2014–15 season before cleaning. Each row describes one attempt. The target, `FGM`, is 1 for a make and 0 for a miss. [Dataset on Kaggle](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs/data)

I randomly assigned whole games to training (60%), validation (20%), and test (20%) sets. I compared logistic regression with Keras neural networks using shot distance, defender distance, shot clock, and other game context. I then trained paired models within four shooting ranges, including and removing defender distance in each pair.

## Results

| All-range model | Test accuracy | Test ROC-AUC | Trainable network parameters |
|---|---:|---:|---:|
| Logistic regression | 60.60% | — | — |
| One hidden layer, 32 units | **61.61%** | **0.640** | 385 |
| Four hidden layers, 256 → 128 → 64 → 32 units | 61.44% | 0.638 | 46,081 |

The 32-unit network achieved the highest all-range test accuracy among the course experiments. Removing shot distance had the largest effect in the feature-removal tests, costing **3.07 percentage points**. Removing defender distance cost **0.66 points** overall, but its contribution was substantially larger near the basket.

For film review, this suggests looking at how much space an offense creates on repeated attempts near the rim. These observational comparisons measure predictive value. Estimating the effect of moving a defender would require a different study design.

## Hidden-layer analysis

I used t-SNE on the same 3,000 validation shots in both representations. Coloring shots by defender distance revealed a visible spacing gradient in the hidden-layer map for attempts from over 5 to 15 feet. I also tested shooter embeddings. The one-dimensional run reached 61.44% test accuracy.

The experiment log includes all 21 course runs, the reference model used for each ablation, and the post-course findings. [Full experiment log](EXPERIMENTS.md)
