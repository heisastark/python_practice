# Python Practice

Hands-on notebooks covering core Python fundamentals and building LLM apps with the Google Gemini API (`google-genai`).

## Files

### Python Fundamentals

| File | Purpose |
| --- | --- |
| [practice.ipynb](practice.ipynb) | Tracks student quiz scores using loops and dictionaries to compute averages, grades, the class topper, and overall class average. |
| [chai_bill_calculator.ipynb](chai_bill_calculator.ipynb) | Calculates chai bills using `*args`, `**kwargs`, and safe input validation with `try`/`except`. |
| [youtube_channel.ipynb](youtube_channel.ipynb) | Models a `YouTubeChannel` class with `subscribe`, `unsubscribe`, and `show_subscribers` methods. |

### Gemini / LLM Practice

| File | Purpose |
| --- | --- |
| [call_llm.ipynb](call_llm.ipynb) | Loads API keys via `.env`, lists available Gemini models, sends basic prompts, and generates constrained recipes with `gemini-3.5-flash-lite`. |
| [llm_memory.ipynb](llm_memory.ipynb) | Demonstrates stateless vs. stateful multi-turn Gemini chat by maintaining a `user`/`model` conversation history. |
| [movie_recommendation_llm.ipynb](movie_recommendation_llm.ipynb) | Builds a scoped movie-recommendation chatbot with a witty persona using `system_instruction`, conversation memory, and a `reset()` helper. |

### Repository Files

| File | Purpose |
| --- | --- |
| [.gitignore](.gitignore) | Excludes secrets (`.env`), virtual environments (`.venv/`), notebook checkpoints, editor settings, and cache files from Git. |
| [LICENSE](LICENSE) | MIT License governing use of this repository. |

## Setup

1. Create and activate a virtual environment (using `uv`):
   ```zsh
   uv venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```zsh
   uv pip install jupyter notebook python-dotenv google-genai
   ```
3. Create a `.env` file in the project root with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```
4. Launch Jupyter Notebook:
   ```zsh
   .venv/bin/jupyter notebook
   ```

## License

This project is licensed under the [MIT License](LICENSE).
