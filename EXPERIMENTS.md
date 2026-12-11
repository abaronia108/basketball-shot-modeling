# NBA shot prediction experiment log

[Project overview](README.md)

## Evaluation

The 21 course experiments below use the final report’s appendix tables. Accuracy is the percentage of shots classified correctly. ROC-AUC measures how often the model ranks a randomly chosen make above a randomly chosen miss, with half credit for ties. Validation loss is binary cross-entropy. Bracketed numbers give the hidden-layer widths in order.

Whole games were assigned to training, validation, and test sets using a 60/20/20 split. The preprocessing code removes missing records and negative touch times, converts the game clock to seconds, applies `log1p` to defender distance, dribbles, and touch time, and fits the scaler on training features. The neural networks use ReLU hidden layers, a sigmoid output, Adam, and early stopping.

## All-range experiments

Logistic regression reached **60.60%** test accuracy using context features and **60.40%** after adding shooter field-goal percentage (FG%). The engineered percentage was calculated separately for each shooter’s two- and three-point attempts.

| Run | Change | Hidden layers | Validation loss | Test accuracy | Test ROC-AUC | Parameters |
|---:|---|---|---:|---:|---:|---:|
| 1 | Initial context model | [32] | 0.6538 | 61.61% | 0.640 | 385 |
| 2 | Add a second hidden layer | [32, 16] | 0.6560 | 61.37% | 0.635 | 897 |
| 3 | Widen both hidden layers | [128, 64] | 0.6166* | 61.48% | 0.630 | 9,729 |
| 4 | Four hidden layers, learning rate 0.001 | [256, 128, 64, 32] | 0.6559 | 61.44% | 0.638 | 46,081 |
| 5 | Run 4 with learning rate 0.0001 | [256, 128, 64, 32] | 0.6565 | 61.25% | 0.635 | 46,081 |
| 6 | Run 4 with learning rate 0.01 | [256, 128, 64, 32] | 0.6561 | 61.47% | 0.626 | 46,081 |
| 7 | Add shooter FG% to run 6 | [256, 128, 64, 32] | 0.6562 | 61.53% | 0.632 | 46,337 |
| 8 | Add shooter FG% and 20% dropout to run 4 | [256, 128, 64, 32] | 0.6565 | 61.35% | 0.633 | 46,337 |
| 9 | Add shooter FG% to run 1 | [32] | 0.6565 | 61.39% | 0.636 | 417 |
| 10 | Remove defender distance from run 9 | [32] | 0.6640 | 60.73% | 0.624 | 385 |
| 11 | Remove shot distance from run 9 | [32] | 0.6719 | 58.32% | 0.603 | 385 |
| 12 | Remove game clock, period, dribbles, and touch time together from run 9 | [32] | 0.6583 | 61.12% | 0.632 | 289 |

*The appendix records 0.6166 for run 3. This value is substantially below neighboring runs and has not been independently verified.*

Run 9 is the reference for all three feature-removal comparisons. Relative to its 61.39% accuracy, removing shot distance cost **3.07 percentage points**, removing defender distance cost **0.66**, and removing the four clock and possession features together cost **0.27**. The last comparison measures their combined contribution.

## Distance-specific experiments

Each model was trained and evaluated within its shooting range. Run 13 used one hidden layer of 32 units. Runs 14–21 used four hidden layers of 256, 128, 64, and 32 units with 20% dropout. All nine runs omitted engineered shooter FG%.

| Run | Shot range (ft) | Defender distance included? | Validation loss | Test accuracy | Test ROC-AUC |
|---:|---|---|---:|---:|---:|
| 13 | 0–5 | Yes, shallow model | 0.6127 | 63.25% | 0.672 |
| 14 | 0–5 | Yes | 0.6165 | 63.79% | 0.672 |
| 15 | 0–5 | No | 0.6413 | 62.01% | 0.626 |
| 16 | >5–15 | Yes | 0.6673 | 58.92% | 0.559 |
| 17 | >5–15 | No | 0.6717 | 58.18% | 0.535 |
| 18 | >15–22 | Yes | 0.6782 | 60.78% | 0.537 |
| 19 | >15–22 | No | 0.6795 | 60.84% | 0.526 |
| 20 | >22 | Yes | 0.6477 | 64.42% | 0.543 |
| 21 | >22 | No | 0.6500 | 64.42% | 0.540 |

Including defender distance raised test ROC-AUC by **0.046**, **0.024**, **0.011**, and **0.003** across the four ranges, respectively. Beyond 22 feet, both versions had 64.42% accuracy. Comparing within each range matters because the proportion of made shots varies with distance.

## Post-course extensions

- **Shooter embeddings.** The context model was extended with a shooter-ID input. A three-dimensional embedding with 20% dropout reached 61.26% test accuracy. A one-dimensional run reached 61.44% with a reported validation loss of 0.65376, close to run 1’s rounded 0.6538. In the ten-dimensional run, training loss continued to fall after validation loss reached its minimum around the second epoch.
- **Hidden-layer visualization.** The course PCA compared inputs and hidden activations. A subsequent t-SNE analysis fitted separate maps of the scaled inputs and 32 hidden activations for the same 3,000 validation shots. Each map was displayed by shooting range and colored by nearest-defender distance. A local color gradient was visible in the hidden representation for the >5–15 ft group. The paired ablations above quantify the predictive value of that feature.

## Interpretation notes

The percentages used in the engineered FG% experiments were computed from training shots, including each training shot’s own outcome. Some validation and test rows were also dropped after the FG% merge. The embedding extension removed that merge, so exact comparisons across versions require matching evaluation rows. A small set of inconsistent two- versus three-point labels was handled separately for the range-specific experiments. The reported metrics are individual runs, and repeated comparisons using the same test games limit how confidently small differences can be generalized.
