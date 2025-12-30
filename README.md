# Recommender Systems Portfolio

## Overview
This folder contains multiple recommender system projects including music and book recommendations using various collaborative filtering techniques.

## Projects in This Folder

### 1. Book Recommendation System (Collaborative Filtering)
**File**: `Book-Recommendation-Collaborative-Filtering.ipynb`

Group-based book recommendation using advanced matrix factorization techniques.

**Technologies**:
- Python
- NumPy, Pandas
- Matrix Factorization
- Collaborative Filtering

**Methods Implemented**:

1. **AF (After Factorization)**
   - Matrix factorization applied
   - Latent factor discovery

2. **BF (Before Factorization)**
   - Direct collaborative filtering
   - User-item similarity

3. **WBF (Weighted Before Factorization)**
   - Weighted similarity metrics
   - Enhanced recommendation accuracy

**Features**:
- Multiple algorithm comparison
- Group recommendation logic
- Rating prediction
- Top-N recommendations

**Application**: Library systems, book clubs, e-commerce

---

### 2. User-Based Collaborative Filtering
**File**: `User-Based-Collaborative-Filtering.ipynb`

Implementation of user-based collaborative filtering for book ratings.

**Technologies**:
- Pandas
- Scikit-learn
- Collaborative Filtering

**Features**:
- Book rating dataset preprocessing
- Data cleaning and validation
- Train-test split (70-30)
- User similarity computation
- Neighborhood-based predictions

**Dataset**: Book ratings with user-item interactions

---

### 3. Music Recommender System
**Located in**: `../04-Music-Recommender-System/`

Content-based music recommendation using audio features.

**Technologies**:
- Librosa (audio processing)
- Neural Networks
- Cosine Similarity

**Features**:
- Audio feature extraction (MFCC, spectral features)
- Genre classification (92% accuracy)
- Content-based filtering
- Top-5 similar songs recommendation

## Recommender System Types Covered

### 1. Collaborative Filtering
- User-based CF
- Item-based CF (implicit)
- Matrix factorization

### 2. Content-Based Filtering
- Audio feature similarity (Music)
- Cosine similarity metrics

### 3. Hybrid Approaches
- Weighted combinations
- Multi-strategy recommendations

## Evaluation Metrics
- Precision and Recall
- RMSE (Root Mean Square Error)
- MAE (Mean Absolute Error)
- Top-N accuracy

## Applications

**E-commerce**:
- Product recommendations
- Cross-selling strategies

**Media & Entertainment**:
- Music streaming (Spotify-like)
- Book discovery platforms
- Content curation

**Libraries & Education**:
- Reading recommendations
- Academic resource suggestions

## Key Techniques

- **Matrix Factorization**: Decomposing user-item matrices
- **Similarity Metrics**: Cosine, Pearson correlation
- **Cold Start Handling**: Strategies for new users/items
- **Data Preprocessing**: Rating normalization, missing value handling

## Skills Demonstrated
- Collaborative filtering algorithms
- Matrix operations and linear algebra
- Feature engineering
- Model evaluation
- Scalability considerations
- Domain-specific applications

## Future Enhancements
- Deep learning-based recommendations
- Real-time recommendation engines
- A/B testing frameworks
- Explainable AI for recommendations
