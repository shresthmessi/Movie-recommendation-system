# Movie-recommendation-system
CineMatch – Movie Recommendation System

CineMatch is a hybrid movie recommendation system that suggests similar movies based on titles and genres. It leverages both TF-IDF (Term Frequency–Inverse Document Frequency) for statistical text similarity and BERT embeddings for deep semantic understanding. By combining these approaches, the system delivers accurate, context-aware, and user-friendly recommendations.

🔑 Features

TF-IDF Model – Finds recommendations using keyword patterns in movie titles and genres.

BERT Model – Uses pre-trained deep learning embeddings to capture meaning and context.

Hybrid Mode – Blends TF-IDF and BERT results for enhanced recommendation quality.

Evaluation Metrics – Includes Precision@N and Recall@N to measure system performance.

Interactive UI – Built with Gradio, providing an easy-to-use web interface.

Data Visualization – Displays similarity scores with colorful bar charts using Matplotlib and Seaborn.

🛠 Tech Stack

Programming Language: Python

Libraries: Pandas, NumPy, Scikit-learn, Transformers (BERT), Gradio, Matplotlib, Seaborn

Dataset: MovieLens dataset (ml-latest-small)

🚀 How It Works

Enter a movie title (e.g., Toy Story, The Godfather, Inception).

Select a recommendation method – TF-IDF, BERT, or Combined.

View the top recommended movies along with similarity scores and genres.

Explore results visually through dynamic bar chart plots.

📊 Example

Input: “Toy Story”

Output: A ranked list of movies such as A Bug’s Life, Monsters, Inc., and Finding Nemo, with similarity scores.

❤️ Built With

CineMatch combines NLP, machine learning, and deep learning techniques to create an intelligent movie recommender. The project demonstrates practical applications of text processing, semantic similarity, and user interface design for real-world recommendation systems.
