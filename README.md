# claude

Claude Code 用のカスタムコマンド・スキル管理リポジトリです。

## このリポジトリについて

[Tarosky](https://github.com/tarosky) が社内で利用している Claude Code の Agent Skills とカスタムコマンド集です。WordPress サイトの保守・プラグイン開発の現場で培ってきたベストプラクティス（ビルドパイプライン、CI/CD、i18n、テスト環境構築など）をスキル化しており、Tarosky 以外の WordPress 開発者の方にもそのままご利用いただけます。

### WordPress 公式 Agent Skills との関係

[WordPress/agent-skills](https://github.com/WordPress/agent-skills) を **補完する位置づけ** です。WordPress 公式スキルが WordPress 全般の基本的な開発支援をカバーするのに対し、本リポジトリは Tarosky が現場で蓄積した運用ノウハウ（`@kunoichi/grab-deps`、`release-drafter`、`wp-env` の構成テンプレートなど）を追加します。両者の併用を想定しており、同名スキルが存在しないため共存可能です。

## セットアップ

任意のディレクトリにクローンし、インストールスクリプトで `~/.claude/` に配置します。

```bash
# クローン
git clone git@github.com:tarosky/claude.git ~/claude-config

# コピーでインストール
~/claude-config/scripts/install.sh

# または、シンボリックリンクでインストール（開発時に便利）
~/claude-config/scripts/install.sh --link
```

既に `~/.claude/skills/` に他のスキル（WordPress 公式など）がある場合でも、同名でない限り共存できます。

```bash
# 何が実行されるか事前確認
~/claude-config/scripts/install.sh --dry-run

# アンインストール（このリポジトリのスキル/コマンドだけを削除）
~/claude-config/scripts/install.sh --uninstall
```

### スキルごとの前提

一部のスキルは外部のツールを使います。

| スキル | 前提 |
|---|---|
| `codex-review` | [Codex CLI](https://github.com/openai/codex) 0.167.0 以上をインストールし、`codex login` でログインしておく |

## ディレクトリ構造

<!-- BEGIN:DIRECTORY_TREE -->
```
.
├── commands/          # カスタムコマンド（.md）
│   ├── migrate-build-system.md
│   └── migrate-cicd-pipeline.md
├── scripts/           # ユーティリティスクリプト
│   ├── install.sh
│   └── sync-readme.mjs
├── skills/            # スキル定義
│   ├── best-practice-extract/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── blog-eyecatch/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── codex-review/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── gas-automation/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── gha-actions-upgrade/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── glotpress-translate/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── node-build-upgrade/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── skill-review/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── t-wada/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── taro-wp-block-theme/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-build-setup/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-ci-setup/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-i18n-setup/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-multi-target/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-org-assets/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-org-blueprint/
│   │   └── SKILL.md (+ scripts/, references/)
│   ├── wp-plugin-evaluate/
│   │   └── SKILL.md (+ scripts/, references/)
│   └── wp-test-setup/
│       └── SKILL.md (+ scripts/, references/)
├── CLAUDE.md          # プロジェクトレベルの開発方針
├── README.md
└── .gitignore
```
<!-- END:DIRECTORY_TREE -->

## コマンド一覧

<!-- BEGIN:COMMANDS -->
| コマンド | 説明 |
|---------|------|
| `migrate-build-system` | WordPress プラグインのビルドシステムを Gulp から npm scripts + @kunoichi/grab-deps v3 に移行します。 |
| `migrate-cicd-pipeline` | WordPress プラグインの CI/CD パイプラインを整理・移行します。 |
<!-- END:COMMANDS -->

## スキル一覧

<!-- BEGIN:SKILLS -->
| スキル | 説明 |
|-------|------|
| `best-practice-extract` | 複数リポジトリを横断してテーマ（CI・ビルド・テスト・命名規則など）の実装を調査し、ベストプラクティスを合議で決定して各リポジトリに一括適用・PR作成まで行う横断標準化スキル。 |
| `blog-eyecatch` | Maintic（ja.wpplatform.maintic.com）のブログ記事タイトルから、アイキャッチ画像(1600x900)とog:image(1200x630)を生成する。記事タイトル一覧が確定した後のバッチ生成、または既存記事のog:image差し替えに使用する。 |
| `codex-review` | Codex CLI（OpenAI）に作業中の差分を読み取り専用でレビューさせ、別系統のモデルによるセカンドオピニオンを得る。指摘はClaudeが1件ずつ根拠を確かめて「採用／却下／要確認」に分け、採用分だけ直す（再レビューはしない）。PR作成前のレビュー、「Codexに見てもらって」「セカンドオピニオンがほしい」ときに使用する。 |
| `gas-automation` | Google Apps Script（GAS）とスプレッドシート/Gmailで社内自動化ツールを作る。空のディレクトリから対話で進め、ノーコーダーでも環境確認・利用形態の決定・コード作成・トリガー設定・引き継ぎ用READMEまで整えられる。「シートを自動で集計したい」「メールを自動で処理したい」「定期的に通知したい」など社内の小さな自動化を作りたいときに使用する。 |
| `gha-actions-upgrade` | GitHub Actions の action を Node 24 で動くバージョンに更新し、アーカイブ済みの action を置き換えて PR を作る。ビルドの Node（node-version）は変えない。更新した workflow がどこで検証できるか（PR／マージ後／手動実行／リリース時）を PR に明記する。「Node.js 20 is deprecated」の警告を消したい、古い action を一括で更新したいときに使用する。 |
| `glotpress-translate` | GlotPress（translate.wordpress.org）からWordPressプラグイン/テーマのPOファイルをダウンロードし、未翻訳文字列をAIで翻訳してインポート用POを出力する。 |
| `node-build-upgrade` | 既存リポジトリの JS/CSS ビルドを Node 24 で動くようにする。変更前のビルド結果を保存し、依存パッケージを更新し、変更前後の CSS を宣言単位で比較し、リリース zip の中身まで確認する。gulp / webpack 4 / node-sass など古いビルド構成のテーマ・プラグインを Node 24 に上げたいとき、ビルドの Node が未指定のリポジトリに Node を指定したいときに使用する。 |
| `skill-review` | スキルセット棚卸しインタビュー。現在のスキル・興味・経験の変化を対話形式で確認し、~/.claude/CLAUDE.md を更新する。四半期に1回の実施を推奨。 |
| `t-wada` | t-wadaに着想を得た言語非依存のテストアドバイザー。テスト基盤を診断し、対話形式で改善計画を作成する。 |
| `taro-wp-block-theme` | WordPressのブロックエディタ(Full Site Editing)を活用したブロックテーマを実装する際のルール集。「ブロックエディタのコア機能を最優先で使う」ことを基本方針とし、テンプレート(templates/parts)、パターン(patterns)、ナビゲーション、クエリループ、レイアウト、theme.json、カスタムフィールド、画像・SVG・背景画像の実装方法など、フロントとエディターの一貫性やユーザーの編集自由度を保つための規約をまとめている。ブロックテーマの新規作成、テンプレート/パターンの実装、theme.jsonの調整、画像や背景・レイアウト・動的コンテンツの扱いを検討するときは必ずこのスキルを参照すること。 |
| `wp-build-setup` | WordPressプラグインのJS/CSSビルドパイプライン（grab-deps, sass, postcss, @wordpress/scripts等）を診断・セットアップする。 |
| `wp-ci-setup` | WordPressプラグイン/テーマのGitHub Actionsワークフロー（test.yml、release-drafter、WordPress.org SVN デプロイ または EC2 rsync デプロイ、WPバージョン監視）を診断・セットアップする。 |
| `wp-i18n-setup` | WordPressプラグインの翻訳基盤を診断・セットアップする。WordPress.org公式プラグインにはGlotPress、それ以外には手動POT/PO/MOワークフローを適用。 |
| `wp-multi-target` | リポジトリ内のプラグイン/テーマ・ターゲットを検出し、テスト・リント・ビルド・デプロイ系スキルが複数構成へ安全に対応できるよう対話プロトコルを提供する。 |
| `wp-org-assets` | WordPress.orgプラグイン用のicon.svg・banner-1544x500.jpg・banner-772x250.jpgを作成する。最初にどのブランドのプラグインかを確認し、タロスカイならTaroskyブランドガイドラインに、それ以外（顧客・別組織など）はそのブランドの素材に沿って作る。プラグインの新規公開時、またはアイコン/バナー未設置のWP監査Issue対応時に使用する。 |
| `wp-org-blueprint` | WordPress.org のプラグインページに Live Preview（WordPress Playground）を出すための blueprint.json を、対話でデモの見せ場を決めて作る。プラグインのコードを読んでシナリオを提案し、デモデータの量・時刻依存・外部依存から作り方を決めて runPHP で投入し、ローカルの Playground で動作確認してから .wordpress-org/blueprints/ に置く。「Live Preview を付けたい」「Playground でデモを見せたい」「blueprint を作りたい」ときに使用する。 |
| `wp-plugin-evaluate` | WordPressプラグインの市場ポジション・健全性・将来性を評価し、継続/サンセット判断の材料を提供する。 |
| `wp-test-setup` | WordPressプラグインのPHPUnit、wp-env、テストスクリプトを診断・セットアップする。 |
<!-- END:SKILLS -->

---

各セクションは `node scripts/sync-readme.mjs` で自動更新されます。
