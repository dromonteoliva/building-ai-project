# building-ai-project
Building AI Course Project

## Mood Music Classifier
Final project for the Building AI course

## Summary
This project builds a simple AI that recommends music based on the user’s mood (happy, chill, focus, sad). It uses basic audio features such as tempo, energy and valence to classify songs using a K-Nearest Neighbors (KNN) model.

## Background
People often don’t know what to listen to and want music that matches their mood instantly. While streaming platforms offer mood playlists, they are generic and not personalized. This project aims to provide a simple mood-based music classifier.
- People waste time choosing music.
- Mood playlists are generic.
- A simple classifier is easy to build and fun to use.
- Personally motivated by combining music and AI.

## How is it used?

The user selects a mood (e.g., happy, chill, focus).
The AI loads a dataset of songs with audio features.
KNN finds the closest matches and returns a list of suggested tracks.

Typical usage contexts:
- Mobile app
- Website
- Desktop utility

Process:
1. User selects mood.
2. System loads dataset.
3. KNN searches for songs with similar features.
4. Playlist is displayed.

Example code:
from sklearn.neighbors import KNeighborsClassifier

model = KNeighborsClassifier(n_neighbors=5)
model.fit(features, moods)

prediction = model.predict([new_song_features])
print(prediction)

## Data sources and AI methods
# Data sources
- Kaggle “Spotify Tracks Dataset”
- Spotify Web API (audio features)
https://developer.spotify.com/documentation/web-api/

# AI methods
- K-Nearest Neighbors (KNN)
- Feature scaling
- Basic exploratory data analysis (EDA)
  
| Feature | Description               |
| ------- | ------------------------- |
| Tempo   | Beats per minute (BPM)    |
| Energy  | Intensity of the track    |
| Valence | Positivity or “happiness” |

## Challenges
This project does not:
- Predict mood perfectly (music taste is subjective)
- Analyze lyrics
- Capture cultural differences in music styles
- Detect mood from live audio

Ethical considerations:
- Mood predictions are approximate
- Users may perceive moods differently
- Classifier can mislabel songs

## What next?

Possible improvements:

Add lyrics sentiment analysis
- Create a web or mobile interface
- Use neural networks for deeper feature representation
- Integrate directly with Spotify to auto-generate playlists
- Allow user feedback to retrain the model

Needed skills for future expansion:
- API integrations
- Frontend development
- More advanced machine learning

## Acknowledgments
- Inspired by Spotify audio feature analysis
- Code examples based on scikit-learn
- Music icon: Musical Notes SVG/ Public Domain
