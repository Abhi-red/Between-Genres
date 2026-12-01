# Between Genres

*Exploring the Sound of Indie, R&B, Hip-Hop, Electronic, and Soul*

**By Abhinav Reddy Cherukupalli**

## Introduction

A song can sound like R&B, carry the rhythm of hip-hop, and use electronic production—all at once. If genre boundaries are difficult to hear, how clearly do they appear in numerical descriptions of the music?

This project asks:

> **Which audio features distinguish indie, R&B, hip-hop, electronic, and soul tracks, and where do they overlap?**

I enjoy these styles and sometimes find them difficult to tell apart. I previously built a Spotify playlist sorter that combined genre tags from multiple services. Here, I investigate the audio characteristics behind those labels. For listeners and people organizing playlists, this offers a way to understand both the patterns that distinguish genres and why one song may fit several categories.

### The dataset

I use the course-provided Spotify Music Tracks dataset, which contains **114,000 rows across 114 genre labels**. It combines track metadata with numerical audio features computed by Spotify. See the [course dataset description](https://dsc80.com/proj04/project4-music/) for its source and feature definitions.

I select **indie, R&B (`r-n-b`), hip-hop, electronic, and soul**, initially giving **5,000 rows**. These styles reflect my listening interests: R&B and soul provide a closely related comparison, while hip-hop and electronic introduce additional contrasts in vocals and production. I retain the original labels instead of combining them.

After removing repeated track–genre pairs, the selection contains **4,987 track–genre assignments representing 4,824 unique tracks**. A row is an assignment of a track to a genre, so the same track can appear under different labels. This overlap is part of the investigation, rather than evidence that each song has one definitive genre.

### Relevant columns

| Column | Description and relevance |
| --- | --- |
| `track_id` | Spotify track identifier, used to recognize repeated tracks and prevent the same track appearing in both training and testing. |
| `track_genre` | Recorded genre label; used to compare groups and as the prediction target. |
| `speechiness` | Presence of spoken words, from 0 to 1; helps describe differences in vocal delivery. |
| `energy` | Perceived intensity and activity, from 0 to 1. |
| `danceability` | Suitability for dancing based on rhythmic characteristics, from 0 to 1. |
| `acousticness` | Confidence that a recording is acoustic, from 0 to 1. |
| `instrumentalness` | A score indicating how likely a track is to contain no vocals, from 0 to 1. |
| `valence` | Musical positiveness, from 0 to 1; describes how positive a track sounds rather than a listener's actual mood. |
| `loudness` | Overall loudness in decibels. |
| `tempo` | Estimated beats per minute; its missing values are investigated in the missingness analysis. |
| `popularity` | Spotify popularity score from 0 to 100, used as a comparison variable in the missingness tests. |
| `explicit` | Boolean explicit-content flag, used to define the final-model fairness groups. |

The project first explores these measurements and tests a focused genre comparison, then predicts genre labels from audio features. These features cannot capture all the cultural, historical, and musical meaning of genre: the goal is to understand useful patterns and their limitations.

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

I first restrict the dataset to the five selected genre labels. This leaves 5,000 rows, but not 5,000 different songs: the source records track–genre assignments, and a track can appear more than once.

I remove **13 repeated track–genre pairs**, retaining their first occurrence, so an identical assignment is not counted repeatedly. I retain assignments of the same track to different genres, because those labels describe the overlap this project investigates. The cleaned selection has **4,987 assignments for 4,824 unique tracks**; **162 tracks** have more than one selected genre label.

I remove `Unnamed: 0`, an exported row-index column rather than a musical measurement. I inspect the audio-feature ranges and missing values. The six inspected features defined on a 0-to-1 scale are within that range. Tempo is missing for **1,015 assignments (20.4%)**; I leave these entries missing for the missingness analysis instead of dropping the affected tracks. The other seven inspected audio features are complete. No date parsing or artist-data join is needed for the audio-feature comparisons presented here.

For overall distributions, I use one row per track to avoid repeatedly counting tracks with multiple labels. The plotted speechiness values agree across assignments of the same track. For genre comparisons and grouped summaries, I retain the distinct assignments: the same song may contribute to more than one genre, so these are descriptive groups rather than independent collections of songs.

The following is the first five rows of the cleaned selection, showing relevant columns:

| Track name | Genre | Speechiness | Energy | Danceability | Acousticness |
| --- | --- | ---: | ---: | ---: | ---: |
| Shootout | electronic | 0.0687 | 0.578 | 0.663 | 0.3120 |
| A Different Way (with Lauv) | electronic | 0.0384 | 0.757 | 0.784 | 0.4950 |
| Middle | electronic | 0.0423 | 0.695 | 0.583 | 0.0141 |
| Iraaday | electronic | 0.0317 | 0.458 | 0.737 | 0.6010 |
| Let Me Love You | electronic | 0.0349 | 0.716 | 0.649 | 0.0863 |

### Univariate analysis

<iframe src="assets/speechiness-distribution.html?v=20261201-audit" title="Interactive histogram of speechiness across unique selected tracks" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

Most unique tracks have low speechiness: approximately **76.6% are below 0.1**, and the median is **0.051**. The smaller number of high values forms a right tail, showing that strong spoken-word characteristics are less common across this combined selection.

### Bivariate analysis

<iframe src="assets/speechiness-by-genre.html?v=20261201-audit" title="Interactive speechiness box plots for five genre labels" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

Hip-hop has the highest median speechiness, approximately **0.095**, compared with approximately **0.042–0.049** for the other genres. The distributions still overlap, so speechiness alone cannot reliably assign every song to its recorded genre.

### Interesting aggregates

Grouping the cleaned assignments by genre gives the following summary. Each track is counted once within a genre, but a track assigned to different genres can appear in multiple groups. Audio-feature summaries are rounded to three decimal places.

| Genre | Tracks | Mean speechiness | Median speechiness | Mean energy | Mean danceability | Mean acousticness |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| indie | 997 | 0.063 | 0.042 | 0.557 | 0.587 | 0.380 |
| r-n-b | 1,000 | 0.089 | 0.046 | 0.638 | 0.614 | 0.371 |
| hip-hop | 991 | 0.130 | 0.095 | 0.682 | 0.736 | 0.195 |
| electronic | 1,000 | 0.082 | 0.049 | 0.695 | 0.653 | 0.177 |
| soul | 999 | 0.060 | 0.042 | 0.534 | 0.600 | 0.402 |

Hip-hop has the highest mean speechiness and danceability, electronic has the highest mean energy, and soul has the highest mean acousticness. These contrasts suggest that different combinations of audio features may help identify genre labels; the overlapping distributions also explain why group averages should not be treated as rules for individual songs.

## Assessment of Missingness

### Missing values and the analysis sample

Tempo is the only column with missing values in the selected five genres: **1,015 of 4,987 track–genre assignments** lack a tempo measurement. The original dataset also has one K-pop observation missing its artist, album, and track names. Those metadata omissions fall outside this project's five-genre selection, and a single observation is insufficient to confidently identify their mechanisms.

Repeated assignments complicate the tempo analysis: **50 tracks have tempo observed in one assignment and missing in another**. I randomly select one assignment per track using a fixed seed, without favoring observed measurements. This produces **4,824 unique tracks**, of which **974 (20.2%)** have missing tempo in the selected assignment.

This sampling avoids treating repeated tracks as independent observations. The tests below describe this representative sample of assignments; tracks from the same artist may still be dependent.

### Missingness dependency tests

I compare the distributions of **popularity** and **energy** between the missing-tempo and observed-tempo groups.

For each variable:

- **Null hypothesis:** Its distribution is the same in the two groups.
- **Alternative hypothesis:** Its distributions differ.
- **Statistic:** The Kolmogorov–Smirnov (KS) statistic, the largest absolute difference between the empirical cumulative distribution functions. It is appropriate for these quantitative variables and captures distributional differences beyond the mean.
- **Procedure:** 5,000 permutations, shuffling the comparison variable while keeping group sizes fixed.
- **Significance level:** 0.05.

| Comparison variable | Observed KS | Permutation p-value | Decision |
| --- | ---: | ---: | --- |
| Popularity | 0.027326 | 0.45211 | Fail to reject the null |
| Energy | 0.192292 | 0.00020 | Reject the null |

There is evidence that **tempo missingness is associated with energy**, while the popularity comparison provides **no evidence of an association** at the chosen significance level. The popularity result does not prove independence. The energy result argues against MCAR under the test assumptions, but cannot by itself establish MAR or rule out NMAR.

<iframe src="assets/tempo-missingness-popularity.html?v=20261201-audit" title="Interactive permutation distribution for the relationship between tempo missingness and popularity" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

The observed popularity KS statistic falls within the range of differences commonly produced by shuffling, consistent with its p-value of approximately 0.452. Consequently, this test does not establish a popularity difference between assignments with and without tempo.

These results matter for the genre investigation because discarding every assignment with missing tempo could change the energy distribution of the retained sample. The predictive models therefore use fully observed audio features and omit tempo rather than removing these tracks.


### Other missing columns in the original source

To address the Spotify-specific missingness requirement, I also check **artists, album_name, and track_name** in the full source data. All three are absent in the same single K-pop row, so they share a missingness indicator; these are not three independent pieces of evidence.

For each field, the null is exchangeability of the missing-row position with respect to popularity, and the alternative is a difference in mean popularity. I use the **absolute difference in means**, with **alpha = 0.05**. Because exactly one row is missing, I enumerate every possible position for that indicator: this gives an **exact permutation test** rather than a simulated one.

| Missing column | Missing rows | Absolute mean-popularity difference | Exact permutation p-value |
| --- | ---: | ---: | ---: |
| artists | 1 | 33.2388 | 0.20747 |
| album_name | 1 | 33.2388 | 0.20747 |
| track_name | 1 | 33.2388 | 0.20747 |

I fail to reject each null. **MCAR is a provisional working description compatible with this comparison**, not a mechanism established by a single missing observation. MAR and NMAR cannot be reliably distinguished here; metadata-retrieval and ingestion logs would help assess a possible recording failure. This auxiliary row-level check covers the source data's missing fields without expanding the modeling task beyond the five selected genres.

For **tempo**, the energy association argues against MCAR. MAR related to observed audio characteristics is a plausible working explanation, while NMAR remains possible for the reasons below. These working assessments do not claim that statistical tests uniquely identify the missingness process.

### Could tempo be NMAR?

I regard tempo as **potentially NMAR**, but the available evidence does not establish its mechanism. A plausible explanation is that an estimation procedure struggles with unusually slow or fast underlying tempos: missingness would then depend on the missing value itself. This is a possible data-generating process, not a verified account of how the course dataset's missing values arose.

Inconsistent tempo availability across assignments of the same track also suggests that recording or collection processes may contribute. **Extraction-confidence scores, collection-batch identifiers, retrieval-failure logs, and documentation of how missing values were introduced** would help distinguish these explanations.

If such observed information explained missingness without additional dependence on the unobserved tempo, MAR could be a reasonable interpretation. Associations with observed variables alone do not prove that condition, and the permutation tests cannot confirm NMAR.

## Hypothesis Testing

### Do hip-hop tracks have higher average speechiness than R&B tracks?

The exploratory box plots suggest that hip-hop tracks tend to have higher speechiness than R&B tracks. I investigate this focused comparison to understand whether an audio measurement can help distinguish two of the genres in the broader project. This test concerns the music itself, not missingness.

### Hypotheses and test design

- **Null hypothesis:** Speechiness has the same distribution for the hip-hop and R&B comparison groups, implying equal population means.
- **Alternative hypothesis:** Mean speechiness is higher for hip-hop than for R&B.
- **Test statistic:** Mean hip-hop speechiness minus mean R&B speechiness.
- **Significance level:** **0.05**, chosen as a conventional decision threshold before running the permutation test.

The difference in means directly answers the question about average speechiness. A larger positive value supports the directional alternative, so the test uses the upper tail rather than both tails. I use a permutation test because, under the null's exchangeability assumption, shuffling speechiness measurements between groups generates a reference distribution without requiring a normal-distribution model.

I retain one observation per track and restrict the comparison to tracks assigned to exactly one of hip-hop and R&B. No tracks in this selection carry both of these labels, so that restriction excludes none. After removing repeated assignments, the comparison contains **991 hip-hop tracks** and **1,000 R&B tracks**. Tracks may still carry another label outside this pair.

### Results

| Quantity | Value |
| --- | ---: |
| Mean hip-hop speechiness | 0.130327 |
| Mean R&B speechiness | 0.089219 |
| Observed difference in means | 0.041108 |
| Number of permutations | 10,000 |
| One-sided permutation p-value | Approximately 0.000100 |

I shuffle the speechiness measurements while preserving the two group sizes and recompute the statistic for each shuffle. None of the 10,000 simulated differences is at least as large as the observed difference. A plus-one correction gives a Monte Carlo p-value of approximately **0.000100**, rather than claiming a p-value of zero.

Because this p-value is below 0.05, I **reject the null hypothesis**. Under the test assumptions, this provides evidence that hip-hop tracks have higher average speechiness than R&B tracks in this comparison.

### Interpretation and limitations

This result helps explain one measurable distinction between these genres, but does not make speechiness a perfect genre identifier: their distributions still overlap. It does not establish that a genre label causes particular audio characteristics.

The direction of the hypothesis was motivated by the exploratory plot, so this is exploratory evidence rather than an independent confirmation. Tracks from the same artist may also be dependent, even though each track occurs only once in the comparison. These limitations prevent treating the result as proof of a universal difference across all hip-hop and R&B music.

## Framing a Prediction Problem

### What is being predicted?

I predict **`track_genre`** from computed audio features, restricted to **indie, R&B, hip-hop, electronic, and soul**. This is **multiclass classification**: the response is one of five categorical labels, rather than a numerical value or a binary outcome.

Genre is the response because the project investigates how these styles differ and overlap in measurable sound characteristics. Classification extends that investigation by asking whether the measurements can predict a recorded label for an unseen track.

Some tracks have several recorded genre assignments. The classifier still produces one label per observation, and evaluation compares that prediction with each assignment. A prediction can therefore be musically plausible while disagreeing with one of a track's recorded labels. The task measures agreement with this dataset, not an authoritative definition of genre.

### Evaluation metric

The primary metric is **macro F1**, the unweighted average of the five per-genre F1 scores. F1 combines precision—how often predictions of a genre are correct—with recall—how many of that genre's recorded assignments are identified.

Macro averaging gives every genre equal weight. I choose it over accuracy alone because an overall correct-prediction rate can conceal poor performance for particular genres. I also report **accuracy** for an intuitive overall summary and inspect a **confusion matrix** to identify the labels being confused.

### Information available at prediction time

Prediction occurs **after a track's audio features have been computed, but before its genre label is supplied to the classifier**. Measurements such as speechiness, energy, danceability, acousticness, instrumentalness, valence, and loudness are therefore available inputs. The model is not processing raw audio or predicting a label before these measurements exist.

I exclude genre tags, artist names, track names, and track IDs as predictors. IDs are used only to keep a track's repeated assignments together when splitting data. Preprocessing and hyperparameter selection use training data only; the baseline and final model are evaluated on the same held-out tracks.

## Baseline Model

### Model and features

The baseline is a **decision-tree classifier with maximum depth 3**, fitted inside a single **`sklearn` Pipeline**. A shallow tree supplies a simple reference before adding features and model complexity.

| Predictor | Feature type | Rationale | Processing |
| --- | --- | --- | --- |
| `speechiness` | Quantitative | Captures spoken-word content and differences in vocal delivery. | Used as provided |
| `energy` | Quantitative | Captures perceived intensity and activity. | Used as provided |

There are **two quantitative predictors, zero ordinal predictors, and zero nominal predictors**. Neither selected predictor has missing values in the analysis data. No categorical encoding or imputation is needed, and a decision tree does not require feature scaling.

### Testing generalization

A fixed-seed **GroupShuffleSplit** allocates approximately 80% of unique tracks to training and 20% to testing. Every assignment of a track remains on one side of the split.

| Dataset | Track–genre assignments | Unique tracks |
| --- | ---: | ---: |
| Training | 3,989 | 3,859 |
| Held-out testing | 998 | 965 |

There are **zero shared track IDs** between training and testing. This prevents the model being evaluated on another copy of a track it has already seen. Artists may appear on both sides, so the evaluation concerns unseen tracks rather than necessarily unseen artists. The final model uses these same observations for a direct comparison.

### Baseline performance

For context, I compare the tree with a classifier that always predicts the most frequent training label. Both are evaluated on the same held-out assignments.

| Model | Test accuracy | Test macro F1 |
| --- | ---: | ---: |
| Most-frequent-label reference | 0.1854 | 0.0626 |
| Depth-3 decision tree | **0.3337** | **0.2738** |

The baseline correctly predicts approximately **33.4%** of held-out assignments. It improves on the simple reference, but I would not consider it a good general-purpose genre classifier: it still misclassifies roughly two-thirds of assignments.

The confusion matrix reveals a particularly important weakness: **the baseline never predicts indie**, so its recall for indie is zero. This illustrates why macro F1 and per-genre errors matter in addition to overall accuracy. Speechiness and energy capture useful differences, but two measurements and a shallow tree do not adequately distinguish all five labels. Overlapping genre assignments also limit exact-label evaluation.

## Final Model

### Additional features and their rationale

The final model retains speechiness and energy and adds **danceability, acousticness, instrumentalness, valence, and loudness**. These describe rhythmic suitability, acoustic production, vocal presence, musical positiveness, and sound intensity. Together they can distinguish recordings that have similar energy or speechiness but differ in other musical characteristics.

I also engineer two features inside the model Pipeline:

| Engineered feature | Definition | Reason for including it |
| --- | --- | --- |
| Energetic danceability | energy × danceability | Scores highly when a track combines intensity with rhythmic suitability for dancing. Neither characteristic alone describes that combination. |
| Acoustic instrumentalness | acousticness × instrumentalness | Scores highly when a recording is both acoustic and likely to lack vocals, distinguishing that combination from acoustic vocal or electronic instrumental music. |

These are interaction scores, not probabilities or rules defining a genre. They offer combined measurements for the axis-aligned splits made by decision trees. The final model uses **seven original quantitative features plus two engineered interactions**.

I omit tempo because it is incomplete and focus on fully observed features. No additional observations are removed, and no categorical encoding or scaling is required. This preserves the baseline's exact training and testing observations.

### Algorithm and hyperparameter selection

The final classifier is a **random forest with 200 trees**. By combining randomized decision trees, a forest can capture nonlinear relationships while reducing the variability of an individual tree.

A single `sklearn` Pipeline contains a `FunctionTransformer` that creates the two interaction features, followed by the random forest. I use **GridSearchCV with three-fold GroupKFold**, keeping assignments of the same track together within every fold. Hyperparameters are selected by **mean validation macro F1 on the training data**, not by the held-out test results.

| Hyperparameter | Values searched | Purpose | Selected value |
| --- | --- | --- | --- |
| `max_depth` | 5, 10, None | Controls individual-tree complexity | None |
| `min_samples_leaf` | 1, 5 | Controls minimum leaf size and regularization | 1 |
| `max_features` | sqrt, 1.0 | Controls how many features are considered at a split | sqrt |

The number of trees is fixed at 200 rather than tuned. The selected settings achieve **mean cross-validation macro F1 of 0.5869**. GridSearchCV then refits the selected Pipeline on the entire training set.

### Improvement over the baseline

Both models are evaluated on the same **998 held-out assignments from 965 unique tracks**.

| Model | Test accuracy | Test macro F1 |
| --- | ---: | ---: |
| Baseline decision tree | 0.3337 | 0.2738 |
| Final random forest | **0.6052** | **0.6024** |

Accuracy improves by approximately **27.2 percentage points**, and macro F1 increases by **0.3286**. The final model correctly predicts approximately **60.5%** of held-out assignments. It also identifies indie tracks, which the baseline never predicted.

The improvement reflects the complete change in inputs, engineered interactions, algorithm, and tuning. Without a separate ablation experiment, I cannot attribute it specifically to either interaction feature. Substantial mistakes remain, and tracks carrying multiple genre labels make exact-label evaluation imperfect.

### What the final model confuses

Rows below are recorded labels and columns are predicted labels.

| Actual / Predicted | indie | r-n-b | hip-hop | electronic | soul |
| --- | ---: | ---: | ---: | ---: | ---: |
| indie | 93 | 29 | 15 | 22 | 26 |
| r-n-b | 21 | 124 | 26 | 19 | 19 |
| hip-hop | 10 | 22 | 136 | 16 | 10 |
| electronic | 19 | 20 | 20 | 143 | 9 |
| soul | 27 | 29 | 17 | 18 | 108 |

For example, 29 soul assignments are predicted as R&B, while 19 R&B assignments are predicted as soul. These mistakes are consistent with overlapping audio characteristics, although prediction errors alone do not establish why the genres overlap.

## Fairness Analysis

### Groups and evaluation metric

I ask whether the final classifier performs worse on **explicit tracks (Group X)** than on **non-explicit tracks (Group Y)**, using the dataset's `explicit` flag. This examines performance across content groups, rather than demographic fairness or fairness in every broader sense.

The metric is **accuracy**, the proportion of recorded genre assignments classified correctly within each group. It directly expresses the reliability of exact-label predictions for each content category. I use only the held-out observations and the final fitted model's fixed predictions.

| Content group | Test assignments | Unique tracks | Accuracy |
| --- | ---: | ---: | ---: |
| Non-explicit | 854 | 824 | 0.593677 |
| Explicit | 144 | 141 | 0.673611 |

### Hypotheses and permutation test

- **Null hypothesis:** Prediction correctness is exchangeable between explicit and non-explicit tracks; their accuracies are equal apart from sampling variation.
- **Alternative hypothesis:** Accuracy is lower for explicit tracks.
- **Test statistic:** Non-explicit accuracy minus explicit accuracy. Larger positive values favor the alternative.
- **Significance level:** **0.05**.

I perform **10,000 permutations**, shuffling the explicit-content flag at the **unique-track level** and assigning the shuffled flag to every recorded assignment of that track. This keeps repeated assignments together. The model, predictions, and correctness indicators remain fixed throughout; **the model is not retrained**.

### Results and conclusion

The observed accuracy gap is approximately **−0.0799**: explicit tracks have approximately **8.0 percentage points higher** accuracy in this test set. The one-sided permutation p-value is **0.968803**.

At significance level 0.05, I **fail to reject the null hypothesis**. This test provides no evidence for the specified alternative that explicit tracks have lower accuracy. The observed difference is in the opposite direction.

This does **not** prove equal performance, establish fairness in every sense, or demonstrate a statistically significant disadvantage for non-explicit tracks. The test was directional; reversing its direction after seeing the result would answer a different question.

Different genre compositions between the content groups may contribute to the accuracy difference, so this comparison does not isolate an effect of explicit content. The groups also have different sample sizes, and tracks from the same artist may be dependent. These limitations qualify the group-performance interpretation.


*Project for DSC 80 at UC San Diego.*
