# ci-workflows

自分のリポジトリで使い回す GitHub Actions の共通ワークフローを置くリポジトリです。

> **状態**：方針だけ決めた段階です。ワークフローはまだありません。

## 目的

- CI の手順を1か所で管理して、新しいリポジトリでも数行で CI を付けられるようにする
- 外部 Actions のバージョン（SHA）を書く場所をこのリポジトリに集めて、更新と安全対策を1か所で済ませる

## 何を共通化するか（3つの層）

| 層 | 中身 | 置き場所 |
| --- | --- | --- |
| ① 言語に関係ないチェック | gitleaks（秘密情報の混入）、actionlint（ワークフローの書き間違い）、zizmor（ワークフローの危険な書き方） | **このリポジトリ** |
| ② 言語ごとの CI | ビルド、テスト、Lint、フォーマット | **このリポジトリ**（言語ごとに1ファイル） |
| ③ デプロイ（CD） | 本番への反映 | **各リポジトリ**（共通化しない） |

### 言語ごとの CI で行うこと

| 言語 | 中身 | 使うリポジトリ |
| --- | --- | --- |
| Go | `go vet`、`go test -race`、`govulncheck`、`gofmt` | todo（backend、notification） |
| Node | 型チェック（`vue-tsc`）、ビルド | todo（frontend） |
| PlatformIO | `pio test -e native`、`pio run`、ファーム容量のレポート | esp32-heater-switch |

### デプロイを共通化しない理由

デプロイ先がリポジトリごとに全く違うため、共通にすると入力項目と条件分岐だらけになります。

- todo：ECS（backend）、S3 + CloudFront（frontend）、EventBridge Scheduler（notification）
- esp32-heater-switch：まだやらない（将来、タグを打ったら `firmware.bin` を GitHub Release に添付する予定）

同じ形のデプロイが2つ以上のリポジトリに出てきたら、そのとき共通化を検討します。

## 予定しているファイル構成

```
.github/
├── workflows/
│   ├── common-checks.yml   # ① 言語に関係ないチェック
│   ├── ci-go.yml           # ② Go
│   ├── ci-node.yml         # ② Node
│   ├── ci-platformio.yml   # ② PlatformIO
│   └── self-check.yml      # このリポジトリ自身の CI（呼び出し用ではない）
├── dependabot.yml
└── CODEOWNERS
```

## 使い方（予定）

各リポジトリには、「いつ・どの権限で・何を呼ぶか」だけを書いた薄いワークフローを置きます。

```yaml
# 例：esp32-heater-switch/.github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  checks:
    uses: k20042kamiya/ci-workflows/.github/workflows/common-checks.yml@v1
  ci:
    uses: k20042kamiya/ci-workflows/.github/workflows/ci-platformio.yml@v1
```

todo のように複数の言語があるリポジトリは、`ci-go.yml` と `ci-node.yml` を両方呼びます。

## いつ動くか

| 種類 | タイミング | 置き場所 |
| --- | --- | --- |
| CI | main 向けの PR を作った・更新したとき（`pull_request`） | このリポジトリのワークフローを呼ぶ |
| CI | main にマージされたとき（`push` to main） | 同上 |
| CD | main にマージされたとき（CI が通った後） | 各リポジトリ（今は todo だけ） |

PR の段階で CI を通し、マージ後にもう一度 CI を通してから CD が動く、という流れです。

## 役割分担

**呼ぶ側（各リポジトリ）が決めること**

- いつ動かすか（`on:`）と、どのファイルの変更で動かすか（`paths:`）
- 前の実行を止める設定（`concurrency`）
- 権限（`permissions`）。呼ばれる側は、呼ぶ側の権限を超えられません

**呼ばれる側（このリポジトリ）の決まり**

- 必要な値は `inputs` で受け取る（作業フォルダ、言語のバージョンなど）
- 秘密情報は必要なものだけ名前を指定して受け取る。`secrets: inherit` は使わない
- 1つのワークフローに全言語を詰め込まない。条件分岐で中身を切り替える作りにしない
- 特定のリポジトリだけのための例外を入れない（必要ならそのリポジトリ側に書く）

## バージョン管理

- 変更は `v1.0.0` のようなセマンティックバージョンで出す
  - 互換性を壊す変更：メジャー（`v2.0.0`）
  - 機能追加：マイナー（`v1.1.0`）
  - 修正：パッチ（`v1.0.1`）
- `v1.0.0` などの個別バージョンは、変更できないリリース（Immutable releases）として出す
- `v1` は「v1 系の最新」を指すタグとして付け替えていく。付け替えるのでリリースにはしない
- 各リポジトリは `@v1` で呼ぶ

## セキュリティ

- **外部 Actions は SHA で固定する**：`uses: actions/checkout@<40文字のSHA>  # v4.2.2` のように書く。タグの付け替えによる乗っ取りを防ぐため
- **SHA 固定を強制する設定**を、このリポジトリと呼ぶ側のリポジトリの両方でオンにする（Settings → Actions → General）
- **外部 Actions はこのリポジトリにまとめる**：各リポジトリには外部 Actions をできるだけ書かない。SHA を管理する場所を1か所にするため
- **Dependabot** で外部 Actions の SHA 更新 PR を自動で作る
- **ワークフロー依存のロックファイル**（`.github/workflows/actions.lock`）は、個人アカウントで使えるかを確かめてから導入する
- **権限は最小にする**：既定は `contents: read`。必要なジョブだけ権限を足す
- **CODEOWNERS** で `.github/workflows/` の変更に自分の承認を必須にする
- `run:` で入れるツールは、バージョンを指定して入れる（例：`pip install platformio==x.y.z`）。SHA 固定の対象は `uses:` だけなので

## 進め方

1. このリポジトリに ① 言語に関係ないチェック と ② PlatformIO の CI を作る
2. esp32-heater-switch から呼ぶ
3. todo の Go と Node の CI を ② に移す。デプロイは todo に残す
4. 似たデプロイが2つ以上になったら、③ の共通化を検討する
