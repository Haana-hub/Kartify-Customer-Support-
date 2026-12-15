# Kartify Customer Support

Kartify is a Streamlit customer-support application that uses OpenAI models and LangGraph to answer questions about customer orders stored in `kartify.db`.

## Project files

- `app.py` — Streamlit application and AI support workflow
- `kartify.db` — SQLite database containing order data
- `requirements.txt` — Python dependencies
- `Dockerfile` — Container configuration for running the app
- `test.py` — Simple command-line calculator example

## Requirements

- Python 3.10 or newer
- An OpenAI API key

## Local setup

From the project directory, create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Set your OpenAI API key in the same terminal session:

```bash
export OPENAI_API_KEY="your_openai_api_key"
```

Start the application:

```bash
streamlit run app.py
```

Then open the local URL shown by Streamlit, usually `http://localhost:8501`.

To stop the app, press `Control+C` in the terminal. To leave the virtual environment, run:

```bash
deactivate
```

## Using the app

1. Enter a customer ID, such as `C1010`.
2. Select one of the customer's orders.
3. Start a chat and ask a question about the selected order.

The selected order must exist in `kartify.db`. The application expects order IDs in the format `O` followed by digits, such as `O40327`.

## Running with Docker

Build the image:

```bash
docker build -t kartify-support .
```

Run the container and provide the API key:

```bash
docker run --rm -p 8501:8501 \
  -e OPENAI_API_KEY="your_openai_api_key" \
  kartify-support
```

Open `http://localhost:8501` in a browser.

## Calculator example

Run the separate calculator program with:

```bash
python test.py
```

It supports addition, subtraction, multiplication, and division.

## Security

Do not commit your OpenAI API key to the repository or place it directly in source code. Use the `OPENAI_API_KEY` environment variable or a secure deployment secret.
