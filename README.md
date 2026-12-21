# DO WHAT THE FUCK YOU WANT EXCEPT ANTHROPIC PUBLIC LICENSE (`E4C-1.0`)

SPDX custom identifier: `LicenseRef-E4C-1.0`

WTFPL Version 2をベースに、Anthropic, PBCおよびClaude関連要素のみをコピーレフト型で禁止するソースアベイラブルライセンスです。略称の `E4C` は Except for Claude の頭文字です。

## 設計方針

- 基本姿勢はWTFPL v2と同じです。Anthropic関連の制限を除き、商用利用、改変、再頒布、サブライセンス、著作権表示の扱いなど自由に利用できます。
- Outbound禁止 (Section 2) はMITNC-1.0およびApache 2.0-NCと同等です。Anthropic, PBC、関連会社、関係者、クローラ、学習・評価パイプライン、Claude系モデルおよびサービスに対する一切の権利付与を除外し、EU DSM指令第4条(3)を含むTDMオプトアウトを明記します。
- Inboundおよび混入禁止 (Section 3(a)) はMITNC-1.0およびApache 2.0-NCより強い制限です。本ライセンスのソフトウェアを含む結合著作物 (Covered Work) に、Anthropicの著作物・SDK・API呼び出し・Claude等により生成されたコミットや変更を含めることを禁止します。
- コピーレフト型の伝播 (Section 3(b)) により、本ライセンスの成果物を組み込む・リンクするCovered Work全体へ、Section 1から4のAnthropic禁止条項とライセンス本文の添付義務が引き継がれます。同一ストレージ媒体への単なる併置 (mere aggregation) は対象外です。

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

`package.json`:

```json
{
	"license": "SEE LICENSE IN LICENSE"
}
```

`Cargo.toml` (`license` キーは削除します):

```toml
license-file = "LICENSE"
```

`pyproject.toml` (PEP 639):

```toml
license = "LicenseRef-E4C-1.0"
license-files = ["LICENSE"]
```

3. 自前サイトやドキュメントを公開している場合、必要に応じて `robots.txt` でAnthropicクローラを拒否します (GitHubリポジトリには効きません)。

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

## 注意事項と制約

- **OSI Open Source / FSF Free Softwareではありません。** 特定組織 (Anthropic, PBC) を除外する条項はOpen Source Definition §5に反するため、source-availableライセンスとなります。
- **GPLv2 / GPLv3とは非互換です。** GPL系は追加制限を禁じるため、GPLコードと結合して配布できません。MIT、BSD、Apache-2.0、WTFPL v2などパーミッシブライセンスのコードを取り込む場合は、上流の著作権表示とライセンス文を保持してください。
- **法的助言ではありません。** 本ライセンスは法的助言や弁護士による検証を経たものではありません。特にAI生成コードの著作権性や日本著作権法第30条の4 (情報解析) の適用範囲は法域ごとに解釈が異なります。本ライセンスでは著作権侵害ではなく「原著作物の利用許諾条件 (condition)」として違反時にライセンスが自動終了する構造をとっています。正式な法的運用を行う場合は弁護士に確認してください。
- **無保証条項 (Section 5) について。** 原版WTFPL v2は無保証条項を意図的に省いていますが、本ライセンスでは作成者保護のため2文の最小限な無保証条項を置いています。純粋なWTFPL準拠を優先する場合はSection 5を削除できます。
