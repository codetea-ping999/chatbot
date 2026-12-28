# 💬 Chatbot template

[日本語](README.ja.md) · [App source](streamlit_app.py) · [Requirements](requirements.txt)

Follow one turn through a single Streamlit script. The app redraws earlier messages, streams an OpenAI Chat Completions reply and keeps the completed text for the next rerun.

![Without a key the app shows a hint. Submitting a prompt with a key sends session history to OpenAI and streams the reply.](docs/session.svg)

## Preview without a key

From the project root in a POSIX shell with Python 3 and venv available:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py --server.address 127.0.0.1
```

Open the local URL printed by Streamlit. Leave **OpenAI API Key** blank. You should see “Please add your OpenAI API key to continue.” The script stops before creating an API client or showing the chat input.

## What happens on submit

- The password field masks the key on screen. The running Streamlit server receives it. Use only a trusted instance.
- A new prompt is appended to `st.session_state.messages`. The request includes the entire session message list, including previous replies. Keep sensitive information out of the chat.
- `st.write_stream` displays the response as it arrives. The app appends the completed reply to session state. There is no durable transcript store or history truncation in this script.

The model identifier is hard-coded as `gpt-3.5-turbo`. Availability and account access are unverified. Live requests require a working key and may incur charges. Dependencies are unpinned and API errors have no custom recovery path.

[Apache 2.0](LICENSE)
