# 🤖 PersonalBot - AI Chatbot

An intelligent chatbot powered by **Google Gemini** and **Streamlit**.

## ✨ Features

- 💬 Interactive chat interface
- 🧠 Powered by Google Gemini 2.5 Flash
- 📝 Conversation history
- 🎨 Clean and modern UI
- 🔒 Secure API key management

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Google Gemini API key

### Installation

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd streamlit_ai_app
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your API key**

   Create a `.env` file in the project root:

   ```plaintext
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

   **Get your API key:**
   - Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Create a new API key
   - Copy and paste it into your `.env` file

4. **Run the application**

   ```bash
   streamlit run app.py
   ```

5. **Open your browser**
   - The app will automatically open at `http://localhost:8501`

## 📁 Project Structure

```
streamlit_ai_app/
│
├── app.py                    # Main application file
├── .env                      # Environment variables (not committed)
├── .gitignore               # Git ignore file
├── requirements.txt         # Python dependencies
├── README.md               # Project documentation
│
└── .streamlit/
    └── secrets.toml        # Streamlit secrets (not committed)
```

## 🔒 Security

- **Never commit your `.env` file or API keys to Git**
- The `.gitignore` file is configured to exclude sensitive files
- API keys are loaded from environment variables only

## 🛠️ Technologies Used

- [Streamlit](https://streamlit.io/) - Web framework
- [Google Gemini](https://ai.google.dev/) - AI model
- [python-dotenv](https://pypi.org/project/python-dotenv/) - Environment variable management

## 📦 Dependencies

Create a `requirements.txt` file with:

```
streamlit
google-generativeai
python-dotenv
```

```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Your Name - [Lucky Sharma](https://github.com/itsluckysharma01)


## 🙏 Acknowledgments

- Google Gemini API for powering the AI responses
- Streamlit for the amazing web framework

## 📞 Support

If you have any questions or issues, please open an issue on GitHub.

---

**Happy Chatting! 🎉**
```
