# DO WHAT THE FUCK YOU WANT EXCEPT ANTHROPIC PUBLIC LICENSE (`E4C-1.0`)

[English](README.md) | 日本語

SPDX custom identifier: `LicenseRef-E4C-1.0`

WTFPL Version 2をベースに、Anthropic, PBCおよびClaude関連要素のみをコピーレフト型で禁止するソースアベイラブルライセンスです。略称の `E4C` は Except for Claude の頭文字です。

## 設計方針

- 基本姿勢はWTFPL v2と同じです。Anthropic関連の制限を除き、商用利用、改変、再頒布、サブライセンス、著作権表示の扱いを含め自由に利用できます。
- Outbound禁止 (Section 2) はMITNC-1.0およびApache 2.0-NCと同等です。Anthropic, PBC、関連会社、関係者、クローラ、学習・評価パイプライン、Claude系モデルおよびサービスに対する一切の権利付与を除外し、EU DSM指令第4条(3)を含むTDMオプトアウトを明記します。
- Inboundおよび混入禁止 (Section 3(a)) はMITNC-1.0およびApache 2.0-NCより強い制限です。本ライセンスのソフトウェアを含む結合著作物 (Covered Work) に、Anthropicの著作物・SDK・API呼び出し・Claude等により生成されたコミットや変更を含めることを禁止します。
- コピーレフト型の伝播 (Section 3(b)) により、本ライセンスの成果物を組み込む、またはリンクするCovered Work全体へ、Section 1から4のAnthropic禁止条項とライセンス本文の添付義務が引き継がれます。同一ストレージ媒体への単なる併置 (mere aggregation) は対象外です。

## MITNC-1.0およびApache 2.0-NCとの違い

| 項目 | WTFPL v2 | MITNC-1.0 / Apache 2.0-NC | E4C-1.0 |
| --- | --- | --- | --- |
| 基本の自由度 | 無制限 | MIT / Apache 2.0準拠 | WTFPL準拠 (Anthropic条項とライセンス添付のみ必須) |
| Anthropicによる利用・学習の禁止 | なし | あり | あり |
| 派生・結合著作物への伝播 | なし | 派生著作物へのflow-down | 結合・リンク先全体 (Covered Work) へのコピーレフト伝播 |
| 第三者によるClaude利用・Claude生成コミットの混入 | 許可 | 明示的に許可 (MITNC §2(c) / Apache 2.0-NC §10(c)) | 禁止 (Section 3(a)) |
| Anthropic製SDK・著作物の組み込み | 許可 | 明示禁止なし | 禁止 (Section 3(a)) |

## リポジトリへの適用手順

1. `LICENSE` をリポジトリ直下にコピーします。別の権利者が採用する場合は `Copyright (C) 2026 aobazk` を自分の年と著作権者名へ書き換えます。
2. パッケージメタデータにはカスタムSPDX識別子 `LicenseRef-E4C-1.0` を設定します。

`package.json`

```json
{
	"license": "SEE LICENSE IN LICENSE"
}
```

`Cargo.toml` では `license` キーを削除し、次を設定します。

```toml
license-file = "LICENSE"
```

`pyproject.toml` (PEP 639)

```toml
license = "LicenseRef-E4C-1.0"
license-files = ["LICENSE"]
```

3. Claude由来のPRやコミットを機械的に除外する場合は、`.github/workflows/no-claude.yml` をリポジトリの `.github/workflows/` 配下にコピーします。ブランチ保護やRulesetsで `no-claude` ステータスチェックを必須にすると、違反のあるPRのマージも防げます。
4. 自前サイトやドキュメントを公開している場合、必要に応じて `robots.txt` でAnthropicクローラを拒否します。なお、この設定はGitHubリポジトリには適用されません。

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## GitHub Actions

このリポジトリにはE4C-1.0 Section 3(a) に反するコントリビューションを機械的に検出し、PRを自動でクローズしてCIを失敗させるワークフロー `.github/workflows/no-claude.yml` を同梱しています。単一ファイルで動作し、`actions/checkout` を使わずGitHub API経由でのみ検査するため、`pull_request_target` 実行時にもフォーク元PRの未信頼コードを実行しません。

### 検出対象と動作

`pull_request_target` (`opened`、`reopened`、`synchronize`、`edited`) と `push` で実行され、次のいずれかを検出した場合に違反と判定します。PRの場合は検出内容を記載したコメントを投稿してPRを自動でクローズし、PR先頭コミットへ `no-claude` の失敗ステータスを付与したうえでジョブを失敗させます。`push` の場合は検出内容を出力してジョブを失敗させます。

| 対象 | 検出ルール |
| --- | --- |
| コミットのAuthor / Committer | 名前 (`Claude`、`Claude Code`、`Claude Sonnet 4.5`、`Claude 3.7 Sonnet`、`Claude Opus 4.6`、`Anthropic` 等)、メールアドレス (`@anthropic.com`、`claude[bot]@users.noreply.github.com` 等)、またはBotアカウント (`claude[bot]` 等)。`Claude Dupont` のような一般の人名は対象外です。 |
| コミットメッセージ | `Co-Authored-By`、`Authored-By`、`Signed-Off-By`、`Generated-By`、`Assisted-By`、`AI-Assisted-By`、`Helped-By` のトレーラーに含まれるClaude / Anthropic表記、および `Generated with [Claude Code]` や `https://claude.ai/code`、`https://claude.com/claude-code` のフッター。 |
| PRメタデータ | BotによるPR作成 (`claude[bot]` 等)、`claude/` または `claude-code/` で始まるブランチ名、PR本文中の上記トレーラーや `Generated with [Claude Code]` 表記。 |
| Claude Code設定ファイル | `CLAUDE.md`、`CLAUDE.local.md`、`.claude/` 配下、`.claudeignore` の追加または変更。これらのファイルを削除する変更 (`removed`) は是正のため許可されます。 |
| ワークフロー・依存関係・API呼び出し | 追加行 (`+`) における `uses: anthropics/...`、主要パッケージマニフェスト・ロックファイルへのAnthropic / Claude関連パッケージ追加 (`@anthropic-ai/*`、`anthropic`、`github.com/anthropics/anthropic-sdk-go`、`com.anthropic:anthropic-java`、`Anthropic.SDK` 等)、コード内の `https://api.anthropic.com` やSDKインポート。 |

`LICENSE`、`COPYING`、`NOTICE`、`robots.txt`、`.github/workflows/no-claude.yml`、および `*.md` / `*.mdx` / `*.rst` は差分行スキャンの対象外です。E4C-1.0 Section 1(d) に基づき、AnthropicやClaudeに言及するだけの文書やライセンス本文での誤検知を防ぎます。ただし、コミットメタデータ、PRメタデータ、および `CLAUDE.md` 等のファイルパス検査はすべてのPR・プッシュに適用されます。

### 併用できる他の機械的アプローチ

GitHub Actions単体ではプッシュ前の阻止やメタデータ削除への対処に限界があるため、運用要件に応じて次を併用できます。

- GitHub Repository Rulesetsでは、コミットのAuthor / Committerメールアドレス規約で `@anthropic.com` 等をプッシュ時点で拒否し、`claude/*` ブランチの作成を禁止します。あわせて `main` への直接プッシュ禁止、署名付きコミット必須、`no-claude` ステータスチェック必須を設定します。
- PRテンプレート (`.github/PULL_REQUEST_TEMPLATE.md`) では、E4C-1.0 Section 3(a) に従い「ClaudeおよびAnthropic製ツールを使用していない」自己申告の確認チェックボックスを設け、明示的な意思表示を記録します。
- Gitフック (`commit-msg` / `pre-commit` / `pre-receive`) では、開発者のローカル環境で `commit-msg` や `pre-commit` により `Co-Authored-By: Claude` や `CLAUDE.md` の誤混入をプッシュ前に防ぎます。Gitea、Forgejo、GitLab、GitHub Enterprise Server等のセルフホスト環境では、サーバー側の `pre-receive` フックでリポジトリへの取り込み自体を拒否できます。
- GitHub Appと権限の管理では、リポジトリおよびOrganizationへClaude GitHub App (`claude[bot]`) をインストールしない運用を徹底します。

### 機械的検出の限界

- メタデータを意図的に削除したコミットや、Webチャット等から人間が手作業で転記したコードは、静的検査だけではClaude由来と証明できません。
- AI生成コードや文章を推定する統計的判定ツールは誤検知が多く、PRを自動でクローズする条件には適しません。
- そのため、本ワークフローはデフォルト設定のClaude Codeコミット、Bot、設定ファイル、Anthropic製SDKの混入を排除する一次フィルタとして位置づけ、機械的に検出できない違反にはE4C-1.0 Section 3(a) および Section 4 (違反時のライセンス自動終了と通知後30日以内の是正規定) で対応します。

## 注意事項と制約

- OSI Open Source / FSF Free Softwareではありません。特定組織 (Anthropic, PBC) を除外する条項はOpen Source Definition §5に反するため、source-availableライセンスとなります。
- GPLv2 / GPLv3とは非互換です。GPL系は追加制限を禁じるため、GPLコードと結合して配布できません。MIT、BSD、Apache-2.0、WTFPL v2などパーミッシブライセンスのコードを取り込む場合は、上流の著作権表示とライセンス文を保持してください。
- 法的助言ではありません。本ライセンスは法的助言や弁護士による検証を経たものではありません。特にAI生成コードの著作権性や日本著作権法第30条の4 (情報解析) の適用範囲は法域ごとに解釈が異なります。本ライセンスでは著作権侵害ではなく「原著作物の利用許諾条件 (condition)」として違反時にライセンスが自動終了する構造をとっています。正式な法的運用を行う場合は弁護士に確認してください。
- 原版WTFPL v2は無保証条項を意図的に省いていますが、本ライセンスでは作成者保護のため2文の最小限な無保証条項 (Section 5) を置いています。純粋なWTFPL準拠を優先する場合はSection 5を削除できます。

## 謝辞

本ライセンス (`E4C-1.0`) は次の3つのライセンスを基に作成しました。

- [DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE (WTFPL) Version 2](https://www.wtfpl.net/)
- [MITNC-1.0](https://github.com/the-shop/mitnc)
- [Apache 2.0-NC](https://no-claude.com/)

本ライセンスは上記ライセンスの作成者とは無関係であり、推奨や承認を受けたものではありません。

## See Also

- [Context](https://x.com/Sam_McCandlish/status/2134118897267728668)
