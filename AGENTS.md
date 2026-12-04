# csp-name-splitter で仕事をするときの決まり（AI エージェント向け）

CSP のネーム用紙（.clip）をレイヤーを保ってページの .clip と作品の .cmc に分けるツール（Python）です。
**2026-12-04 に引退し、アーカイブしました**（作者「もう使っていない」）。新しい作業はここでせず、name-studio（ネーム用紙の取り込み・CSP への書き出し）か csp-format（形式の仕様）で行います。name-studio の CI との突き合わせもやめました。

## まず読む: 要求定義書

- [docs/requirements.md](docs/requirements.md) — このリポジトリの下位要求（SP）と要求仕様
- プロジェクト全体の目的・上位要求・制約・進め方の正本: name-studio の [docs/requirements/README.md](https://github.com/nanikasheila/name-studio/blob/main/docs/requirements/README.md)

要求を変える・足すときは、先に要求定義書を直し、同じ PR に入れます。

## とくに守ること

- ネーム用紙・原稿は読むだけ、写しに書く。作品をリポジトリに入れない（テストは合成ファイル）。
- 読み取りの振る舞いを変えたら、name-studio の `REFERENCE_REF` を上げる PR を組で出す（SP4）。
- CSP の形式の正本は csp-format の `docs/spec/`。新しく分かったことはそちらに書く（SP5）。
- 開発の流れの決まりは [.github/copilot-instructions.md](.github/copilot-instructions.md) にもある。
