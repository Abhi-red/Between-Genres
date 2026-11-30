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

<iframe src="assets/speechiness-distribution.html" title="Interactive histogram of speechiness across unique selected tracks" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

Most unique tracks have low speechiness: approximately **76.6% are below 0.1**, and the median is **0.051**. The smaller number of high values forms a right tail, showing that strong spoken-word characteristics are less common across this combined selection.

### Bivariate analysis

<iframe src="assets/speechiness-by-genre.html" title="Interactive speechiness box plots for five genre labels" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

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

<iframe src="assets/tempo-missingness-popularity.html" title="Interactive permutation distribution for the relationship between tempo missingness and popularity" width="100%" height="570" frameborder="0" loading="lazy"></iframe>

The observed popularity KS statistic falls within the range of differences commonly produced by shuffling, consistent with its p-value of approximately 0.452. Consequently, this test does not establish a popularity difference between assignments with and without tempo.

These results matter for the genre investigation because discarding every assignment with missing tempo could change the energy distribution of the retained sample. The predictive models therefore use fully observed audio features and omit tempo rather than removing these tracks.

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

*This is a DSC 80 project at UC San Diego. The remaining report sections are being prepared.*
