# Kartify Order Query Chatbot

Kartify is a Streamlit app for asking questions about a selected order. Customers can check delivery status, ask for tracking details, and ask whether an item qualifies for a return or replacement. The chatbot reads from SQLite and answers questions. It cannot change an order or initiate a return.

## Run locally on Windows

Use 64-bit Python 3.13 and PowerShell. Run the commands from the project root so the app can find `config.json` and `kartify.db`.

### 1. Install dependencies

If you already have a working `.venv`, skip the first command.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

These commands use the virtual environment directly, so you can run them without activating it.

### 2. Configure model access

The app reads both settings from `config.json` at startup. Use credentials for an endpoint that supports `gpt-4o` and tool calling. For OpenAI, the file format is

```json
{
  "OPENAI_API_KEY": "replace-with-your-key",
  "OPENAI_API_BASE": "https://api.openai.com/v1"
}
```

> **Keep your key private.** Git already tracks `config.json`, so adding it to `.gitignore` alone will not prevent commits. Keep local credentials out of commits. If a real key was shared, revoke it and create a new one.

### 3. Start Streamlit

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Open the local URL printed in PowerShell, usually [http://localhost:8501](http://localhost:8501). Press **Ctrl+C** in the terminal to stop the server.

## Try a conversation

1. Enter customer ID `C1000` and click **Fetch Orders**. The included database has three orders for this ID.
2. Select an order from **Your orders**, review the product and status, and click **Start Chat**.
3. Ask “Has this order been delivered?” Then try “What’s the tracking number?” or “Can I return this item?”
4. Click **New Session** in the sidebar to clear the conversation and choose another order.

## How a question is answered

Streamlit keeps the selected order and chat history in session state. LangGraph routes each question through the workflow in [app.py](app.py).

1. An intent classifier determines whether the question belongs in the order support workflow.
2. The LangChain agent can call `fetch_order_details` to look up the order in the `orders` table of `kartify.db`.
3. A second model call scores the draft for groundedness and precision. A score below 0.75 on either measure can trigger another attempt, up to the configured limit.
4. Safety checks review the response and conversation before the app displays the result.

One question can generate several billable API calls. Conversation text and order details may be sent to the configured model provider.

## Limitations

- A customer ID alone does not verify identity. Use demo data until authentication and order access checks are in place.
- The agent prompt uses a fixed date of **25 July**. Verify time-sensitive return and replacement answers against the actual date.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Pandas installation fails with a Meson or `vswhere.exe` error | Use the current [requirements.txt](requirements.txt). It pins pandas 2.2.3 and NumPy 2.1.3, which have prebuilt wheels for 64-bit Windows Python 3.13. |
| No orders appear for `C1000` | Start Streamlit from the folder containing the supplied `kartify.db`. SQLite can create an empty database if the file is missing. |
| Model authentication or access fails | Check both values in `config.json`, confirm the endpoint allows `gpt-4o`, and restart Streamlit. |
