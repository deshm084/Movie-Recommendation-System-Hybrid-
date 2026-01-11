# 🎬 Movie Recommendation System (Hybrid)

A dual-strategy recommendation engine using the MovieLens dataset. This project explores the trade-offs between Content-Based Filtering and Collaborative Filtering.

## 🧠 The Logic
### 1. Content-Based Filtering
* **How it works:** Uses **Cosine Similarity** on movie genres. If you like a movie tagged "Sci-Fi", it recommends other "Sci-Fi" movies.
* **Pros:** Solves the "Cold Start" problem for new items.
* **Cons:** Lacks serendipity (recommends more of the same).

### 2. Collaborative Filtering (Item-Based)
* **How it works:** Uses a **Correlation Matrix** on User-Item ratings. It finds movies that have similar rating patterns across thousands of users.
* **Pros:** Captures complex human tastes ("People who like *The Godfather* also like *Goodfellas*").
* **Cons:** Struggles with new movies that have no ratings yet.

## 🛠 Tech Stack
* **Python** (Pandas, NumPy)
* **Scikit-Learn** (Cosine Similarity)
* **Data:** MovieLens Small Dataset (100k ratings)

## 📊 Sample Output for "Toy Story"
* **Content-Based:** *Antz, Emperor's New Groove* (Matches Genre)
* **Collaborative:** *Star Wars: Episode IV, Independence Day* (Matches User Taste)
