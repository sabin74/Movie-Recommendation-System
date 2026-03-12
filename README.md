# 🎬 Movie Recommendation System

## Your Personal Movie Guide Powered by Machine Learning

Hey there! 👋 Welcome to my Movie Recommendation System project. I built this during my Machine Learning internship at **Miss Misoo Production**, and I'm super excited to share it with you!

Think of this as your friendly neighborhood movie buff who knows your taste inside out and always has the perfect movie suggestion for you. Whether you're into classic dramas, sci-fi adventures, or quirky comedies - I've got you covered!

---

## 📸 Live Demo

**[Click here to try the live app!](https://your-streamlit-app-link.streamlit.app)** 

---

## 🎯 What's This All About?

Remember those evenings when you spend 30 minutes scrolling through Netflix, unable to decide what to watch? Yeah, me too. That's exactly why I built this!

This system learns from millions of movie ratings to understand what makes you tick. It's like having a friend who:
- Knows you've watched and loved "The Shawshank Redemption"
- Realizes you're a sucker for Christopher Nolan movies
- Suggests "Prisoners" because you liked thrillers with intense performances

And the best part? It does all this in milliseconds!

---

## ✨ Cool Stuff It Can Do

- **🎯 Smart Recommendations**: Get 10 personalized movie suggestions based on your taste
- **🤔 "Why This Movie?"**: Curious why something was recommended? Click and find out!
- **📊 Explore Movies**: See what's popular, what's highly rated, and discover hidden gems
- **👥 Works for Everyone**: Whether you're a new user or a movie buff with 1000+ ratings
- **🎭 Genre Magic**: Tell it your favorite genres, and it'll find similar movies

---

## 🧠 How I Built It (The Nerdy Stuff)

I experimented with several approaches to find what works best:

### The Models I Tried

| Model | What It Does | How Well It Works |
|-------|--------------|-------------------|
| **Simple Average** | Guesses everyone likes the same movies | RMSE: 1.11 (meh) |
| **Movie Average** | Recommends based on movie popularity | RMSE: 0.98 (better) |
| **User Average** | Considers your rating style | RMSE: 1.03 (okay) |
| **KNN with Users** | Finds similar users | RMSE: 0.97 (getting there) |
| **KNN with Movies** | Finds similar movies | RMSE: 0.99 (not bad) |
| **SVD (Matrix Factorization)** | The magic sauce! | RMSE: 0.87 (wow!) |
| **Tuned SVD** | Optimized to perfection | **RMSE: 0.85** (🏆 winner!) |
| **Neural Network** | Deep learning approach | RMSE: 0.88 (close second) |

### Why SVD Won the Race

The tuned SVD model emerged as the champion because it:
- **Understands hidden patterns**: Captures those subtle "why" behind your preferences
- **Handles sparsity well**: Even with 95% missing data, it still works great
- **Scales beautifully**: From 1 user to 6000+ without breaking a sweat

---

## 📊 What I Discovered (The Fun Facts)

After digging through 1 million ratings, here's what jumped out:

1. **People are nice raters**: Average rating is 3.58 out of 5. We're an optimistic bunch!
2. **Drama dominates**: Most watched and most loved genre. We all love some drama, don't we?
3. **The long tail**: 12% of movies are "cold" (barely any ratings). My system helps them get discovered!
4. **Power users exist**: Some folks rated 1000+ movies. Thank you, you beautiful movie enthusiasts!

---

## 🚀 Quick Start Guide

### Option 1: Use the Live App (Easiest!)
Just head to **[this link](https://your-streamlit-app-link.streamlit.app)** and start exploring!

### Option 2: Run It Yourself

1. **Grab the code**
```bash
git clone https://github.com/yourusername/movie-recommendation-system.git
cd movie-recommendation-system
```

2. **Install the goodies**
```bash
pip install -r requirements.txt
```

3. **Fire it up!**
```bash
streamlit run app.py
```

4. Open your browser and go to `http://localhost:8501`

---

## 🎮 How to Use the App

### Step 1: Enter Your User ID
Type any number from 1 to 6040. Each ID is a real person from the MovieLens dataset with their own unique taste.

### Step 2: Choose How Many Movies You Want
Pick 5, 10, or 20 recommendations. I'd suggest 10 - enough to find something good, not too many to overwhelm!

### Step 3: Select Your Flavor
- **Collaborative Filtering**: Finds people like you and recommends what they loved
- **Content-Based**: Finds movies similar to ones you've enjoyed
- **Hybrid**: The best of both worlds!

### Step 4: Click and Explore!
Hit that shiny "Get Recommendations" button and watch the magic happen. Each recommendation comes with:
- Movie title and year
- Genre tags
- Predicted rating (how much I think you'll like it)
- A "Why?" button (because I believe in transparency!)

---

## 📁 Project Structure (For the Curious)

```
movie-recommendation-system/
│
├── app.py                 # The main app - where all the magic happens
├── requirements.txt       # All the Python packages you'll need
├── .streamlit/
│   └── config.toml       # Makes the app look pretty
│
├── notebooks/
│   ├── 01_Data_Preparation_and_EDA.ipynb  # Where I cleaned the data
│   └── 02_Modeling.ipynb                   # Where I trained the models
│
├── models/                # The brains of the operation
│   ├── best_model.pkl     # The champion SVD model
│   ├── global_stats.pkl   # Interesting stats about the data
│   └── recommender_pipeline.pkl  # The complete recommendation pipeline
│
└── artifacts/             # Cleaned and processed data
    ├── processed_data.csv
    └── user_item_matrix.pkl
```

---

## 🛠️ Built With

- **Python 3.9** - The language of choice for data magic
- **Streamlit** - Turns Python scripts into beautiful web apps (seriously, it's magic!)
- **scikit-learn & Surprise** - For all the ML heavy lifting
- **TensorFlow** - When I needed to go deep (literally, deep learning)
- **Pandas & NumPy** - My data wrangling buddies
- **Plotly** - Makes boring numbers into beautiful charts

---

## 🤔 Challenges I Faced (And How I Solved Them)

### The Cold Start Problem
**Problem**: What if a new user joins with zero ratings? Or a new movie appears with no history?

**Solution**: Built smart fallback strategies!
- New users? Show popular movies in their preferred genres
- New movies? Find similar movies based on genre and style

### The Sparsity Nightmare
**Problem**: 95% of the user-movie matrix is empty. That's like having a puzzle with 95% missing pieces!

**Solution**: Matrix Factorization (SVD) to the rescue! It finds hidden patterns even in sparse data.

### The "Why Should I Trust This?" Problem
**Problem**: Users want to know why something was recommended

**Solution**: Added an explanation feature that shows:
- "Recommended because you loved Inception and The Prestige"
- "People like you who enjoyed Fight Club also liked..."

---

## 📈 What's Next?

I'm not done yet! Here's what I'm planning:

- [ ] **Real-time learning**: Update recommendations as you rate more movies
- [ ] **Social features**: "Your friend who liked these movies also enjoyed..."
- [ ] **Movie trailers**: Show trailers right in the app
- [ ] **More explanation types**: "Because you watched this 3 times..."
- [ ] **Mobile app**: Take recommendations on the go!

---

## 👨‍💻 About Me

Hi! I'm **Sabin Lamsal**, a Machine Learning Intern at Miss Misoo Production. I built this project to solve a real problem we all face - the paradox of choice when it comes to movies.

I love:
- 🎥 Watching movies (obviously!)
- 🤖 Building intelligent systems
- ☕ Coffee while coding
- 📚 Learning new things every day

Connect with me:
- [LinkedIn](https://linkedin.com/in/yourprofile)
- [GitHub](https://github.com/yourusername)
- [Twitter](https://twitter.com/yourhandle)

---

## 📄 License

This project is open source and available under the MIT License. Feel free to use it, learn from it, and make it better!

---

## 🙏 Shoutouts

- **MovieLens Team** - For providing this amazing dataset
- **Miss Misoo Production** - For the opportunity and guidance
- **You** - For checking out my project!

---

## ⭐ Like This Project?

If you found this useful or interesting, please:
- ⭐ Star the repository on GitHub
- 🐛 Report any bugs you find
- 💡 Suggest new features
- Share it with fellow movie buffs!

---

*Built with ❤️ and lots of ☕ by Sabin Lamsal*  
*Machine Learning Intern @ Miss Misoo Production*  
*Last Updated: March 2026*

---

**[⬆ Back to Top](#-movie-recommendation-system)**
