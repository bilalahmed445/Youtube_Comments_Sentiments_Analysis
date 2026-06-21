# YouTube Comments Sentiment Analysis

A web application built with Streamlit that analyzes sentiment of YouTube video comments using machine learning. The application scrapes comments from YouTube videos, performs sentiment analysis, and provides interactive visualizations including sentiment distribution, word clouds, and categorized comment lists.

## 🚀 Features

- **YouTube Comment Scraping**: Automatically extracts comments and replies from any YouTube video using the YouTube Data API v3
- **Sentiment Analysis**: Classifies comments into three categories:
  - **Positive**: Comments with positive sentiment (score ≥ 0.6)
  - **Negative**: Comments with negative sentiment (score ≤ 0.2)
  - **Neutral**: Comments with neutral sentiment (score < 0.00001)
- **Interactive Visualizations**:
  - Sentiment ratio count plot showing distribution of sentiments
  - Word cloud visualization of all comments
  - Top liked comments display
  - Filtered views for positive and neutral comments
- **User-Friendly Interface**: Clean Streamlit-based web interface with sidebar navigation

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- Python 3.7 or higher
- pip (Python package manager)
- YouTube Data API v3 key ([Get one here](https://console.cloud.google.com/apis/credentials))

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ZAINX_Youtube_COmments_Sentiments-Analysis-main.git
   cd ZAINX_Youtube_COmments_Sentiments-Analysis-main
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up YouTube API Key**
   - Obtain a YouTube Data API v3 key from [Google Cloud Console](https://console.cloud.google.com/)
   - Open `Preprocessing.py` and replace the API key on line 16:
     ```python
     api_key = "YOUR_YOUTUBE_API_KEY_HERE"
     ```
   - ⚠️ **Security Note**: For production use, consider using environment variables instead of hardcoding the API key.

5. **Ensure model files are present**
   - The application requires `model1.pkl` (trained sentiment analysis model) and `counter1.pkl` (CountVectorizer) to be in the project directory.
   - If these files are missing, you'll need to train a model first or obtain them separately.

## 🚀 Usage

1. **Run the Streamlit application**
   ```bash
   streamlit run app.py
   ```

2. **Access the application**
   - The application will automatically open in your default web browser
   - If not, navigate to `http://localhost:8501`

3. **Analyze YouTube Comments**
   - Enter a YouTube video URL in the input field
   - Click the "Analyze" button
   - Wait for the analysis to complete (this may take a few moments depending on the number of comments)
   - Explore the visualizations and categorized comments

## 📁 Project Structure

```
ZAINX_Youtube_COmments_Sentiments-Analysis-main/
│
├── app.py                  # Main Streamlit application
├── Preprocessing.py        # Helper functions for data processing and API calls
├── model1.pkl             # Pre-trained sentiment analysis model
├── counter1.pkl           # CountVectorizer for text preprocessing
├── youtube-comments.csv   # Output file containing scraped comments
├── requirements.txt       # Python dependencies
├── Procfile              # Heroku deployment configuration
├── setup.sh              # Deployment setup script
└── README.md             # This file
```

## 🔧 How It Works

1. **URL Processing**: The application extracts the video ID from the provided YouTube URL
2. **Comment Scraping**: Uses YouTube Data API v3 to fetch top-level comments and their replies
3. **Data Cleaning**: Removes special characters and normalizes text for better analysis
4. **Sentiment Prediction**: 
   - Uses a pre-trained machine learning model (loaded from `model1.pkl`)
   - Vectorizes comments using CountVectorizer (loaded from `counter1.pkl`)
   - Predicts sentiment scores and classifies comments accordingly
5. **Visualization**: Generates interactive charts and displays categorized results

## 📊 Technologies Used

- **Streamlit**: Web application framework
- **Pandas**: Data manipulation and analysis
- **Google API Python Client**: YouTube Data API integration
- **Scikit-learn**: Machine learning model and vectorization
- **Joblib**: Model serialization and loading
- **WordCloud**: Word cloud generation
- **Matplotlib & Seaborn**: Data visualization
- **Python**: Programming language

## 🌐 Deployment

The project includes configuration files for Heroku deployment:

- **Procfile**: Defines the web process for Heroku
- **setup.sh**: Configures Streamlit for production environment

To deploy on Heroku:

1. Create a Heroku account and install Heroku CLI
2. Create a new Heroku app
3. Set environment variables for your YouTube API key
4. Push the code to Heroku:
   ```bash
   git push heroku main
   ```

## ⚠️ Important Notes

- **API Key Security**: The current implementation has the API key hardcoded. For production, use environment variables:
  ```python
   import os
   api_key = os.getenv('YOUTUBE_API_KEY')
   ```

- **API Quotas**: YouTube Data API v3 has daily quotas. Be mindful of usage limits when scraping multiple videos.

- **Model Files**: Ensure `model1.pkl` and `counter1.pkl` are present in the project directory. These should be trained separately or obtained from the project maintainer.

- **Rate Limiting**: The YouTube API has rate limits. For videos with many comments, the scraping process may take time.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- YouTube Data API v3 for comment scraping
- Streamlit community for the excellent framework
- All contributors and users of this project

## 📧 Contact

For questions, issues, or contributions, please open an issue on the GitHub repository.

---

**Made with ❤️ by ZAINX**
