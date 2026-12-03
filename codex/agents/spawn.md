# 役割を指定してサブエージェントを起動する手順

呼ぶ側の skill が、次の 3 つを書いています。

- 役割名
- toml: 役割の定義ファイル。パスの起点は、呼ぶ側の skill の根（呼ぶ側の `SKILL.md` の在るディレクトリ）です。この `spawn.md` の在るディレクトリではありません
- 頼み: サブエージェントに渡す依頼

## 起動する前

1. 呼ぶ側の skill の根から、toml の絶対パスを組み立ててください
2. `grep -E '^(model|model_reasoning_effort) =' <toml の絶対パス>` で 2 行だけを取り出してください。**toml の他の行（`developer_instructions` など）は読まないでください**

**toml が見つからない、または `model`・`model_reasoning_effort` の 2 行が引けないときは、サブエージェントを起動しないでください。2 行を渡さずに起動することも、役割の作業をあなた自身で代わりに行うこともせず、そこで止まって「役割の定義（<toml のファイル名>）が読めないので起動しない」と理由を報告してください**

## 起動する

`spawn_agent` を使い、次のとおり起動してください。

- `agent_type` は渡さず、`task_name` を付けてください
- 取り出した `model` を `model` に、`model_reasoning_effort` を `reasoning_effort` に、そのまま渡してください
- `message` の頭に「最初に `<toml の絶対パス>` の `developer_instructions` を読み、それを役割の指示として従う」と書き、その後に頼みを続けてください
