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

*This is a DSC 80 project at UC San Diego. The remaining report sections are being prepared.*
