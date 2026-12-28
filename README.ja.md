# 💬 Chatbot template

[English](README.md) · [実装](streamlit_app.py) · [依存パッケージ](requirements.txt)

Streamlitの短いスクリプトで、履歴の再表示、OpenAIへの送信、返答のストリーミング表示までを追えるサンプルです。

![キーが空なら案内を表示。キーと入力があれば履歴をOpenAIに送り、応答を順次表示してセッションに保持](docs/session.svg)

## キーを使わずに初期画面を確認する

Python 3とvenvを使い、リポジトリ直下のPOSIXシェルで実行します。

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py --server.address 127.0.0.1
```

ターミナルに表示されたローカルURLを開きます。**OpenAI API Key** を空欄にすると「Please add your OpenAI API key to continue.」と表示されます。この時点ではAPIクライアントを作成せず、チャット入力欄も表示しません。

## 送信範囲と制約

- キーは画面上では伏せ字ですが、実行中のStreamlitサーバーに渡ります。信頼できる環境でのみ扱ってください。
- 入力を送信すると、今回の質問と過去の応答を含むセッション内の全メッセージがOpenAIに渡ります。個人情報や機密情報は入力しないでください。
- 返答を順次表示し、完了後にセッションへ追加します。スクリプトに履歴の永続保存や長い履歴の切り詰め機能はありません。
- モデル名は `gpt-3.5-turbo` 固定です。利用可否、アカウント権限、実際の応答は未確認です。実送信には有効なキーが必要で、料金が発生する場合があります。依存バージョンは固定されておらず、APIエラーからの独自の復旧処理もありません。

[Apache 2.0](LICENSE)
