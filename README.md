# ci-workflows

自分のリポジトリで使い回す GitHub Actions の共通ワークフローを置くリポジトリです。

> **状態**：`common-checks.yml` と `ci-platformio.yml` があります。Go と Node はまだです。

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

## ファイル構成

```
.github/
├── workflows/
│   ├── common-checks.yml   # ① 言語に関係ないチェック
│   ├── ci-go.yml           # ② Go（未作成）
│   ├── ci-node.yml         # ② Node（未作成）
│   ├── ci-platformio.yml   # ② PlatformIO
│   └── self-check.yml      # このリポジトリ自身の CI（呼び出し用ではない）
├── dependabot.yml
└── zizmor.yml
```

## ワークフロー

### common-checks.yml

入力はありません。

| ジョブ | 中身 |
| --- | --- |
| actionlint | ワークフローの書き間違い（`run:` の中は shellcheck でも検査） |
| zizmor | ワークフローの危険な書き方（SHA 固定漏れ、権限の広すぎ、スクリプトインジェクションなど） |
| gitleaks | 全履歴の秘密情報の混入。ログに秘密情報が出ないよう伏せ字にする |

### ci-platformio.yml

| ジョブ | 中身 |
| --- | --- |
| Test | `pio test`（PC上のテスト） |
| Build | `pio run` と、RAM・フラッシュ使用量をジョブのサマリーに出す（ビルドが失敗しても出す） |

| 入力 | 既定値 | 説明 |
| --- | --- | --- |
| `working-directory` | `.` | `platformio.ini` があるフォルダ |
| `test-environments` | `native` | テストする環境（スペース区切り）。空ならテストしない |
| `build-environments` | `""` | ビルドする環境（スペース区切り）。空なら `platformio.ini` の `default_envs`。どちらもなければ失敗する（※） |
| `python-version` | `3.13` | PlatformIO を動かす Python |
| `platformio-version` | `6.2.0` | PlatformIO のバージョン |

※ `pio run` は環境を指定しないと、`default_envs` がなければ全環境をビルドします。テスト用の `native` 環境までビルドして `Arduino.h` がないと失敗するので、ビルド対象が決まらないときは分かりやすいメッセージで止めます。

## 使い方

各リポジトリには、「いつ・どの権限で・何を呼ぶか」だけを書いた薄いワークフローを置きます。

```yaml
# 例：esp32-heater-switch/.github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  # PR は新しいプッシュで古い実行を止める。main はマージごとに最後まで流す
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  checks:
    permissions:
      contents: read
    uses: k20042kamiya/ci-workflows/.github/workflows/common-checks.yml@v1
  ci:
    permissions:
      contents: read
    uses: k20042kamiya/ci-workflows/.github/workflows/ci-platformio.yml@v1
```

todo のように複数の言語があるリポジトリは、`ci-go.yml` と `ci-node.yml` を両方呼びます。

### 呼ぶ側に必要な zizmor の設定

zizmor は既定で、`actions/*` 以外をタグで呼ぶと SHA 固定漏れとして失敗にします。このリポジトリを `@v1` で呼べるように、呼ぶ側のリポジトリに `.github/zizmor.yml` を置きます。

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        "k20042kamiya/*": ref-pin   # 自分の共通ワークフローはタグでよい
        "*": hash-pin               # それ以外は actions/* も含めて SHA 固定
```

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
- **Dependabot** で外部 Actions の SHA 更新 PR を自動で作る。出たばかりのバージョンは乗っ取りの可能性があるので、7日待ってから更新する
- **ツールのバージョンは手動で上げる**：actionlint、gitleaks、zizmor、PlatformIO は Dependabot の対象外。上げるときはバージョンとチェックサム（SHA256）を一緒に書き換える
- **`$/` の自リポジトリ参照はまだ使わない**：actionlint が未対応なので、このリポジトリ内の呼び出しは `./` のまま。zizmor の該当ルールは `.github/zizmor.yml` で止めている
- **ワークフロー依存のロックファイル**（`.github/workflows/actions.lock`）は、個人アカウントで使えるかを確かめてから導入する
- **権限は最小にする**：既定は `contents: read`。必要なジョブだけ権限を足す
- **ブランチ保護**：main は「CI が通らないとマージできない」だけを必須にする。1人で運用していて自分の PR は自分で承認できないので、レビューの承認は必須にしない（CODEOWNERS も置かない）
- `run:` で入れるツールは、バージョンを指定して入れる（例：`pip install platformio==x.y.z`）。SHA 固定の対象は `uses:` だけなので

## 進め方

1. ~~このリポジトリに ① 言語に関係ないチェック と ② PlatformIO の CI を作る~~（済）
2. `v1.0.0` を出して、esp32-heater-switch から呼ぶ
3. todo の Go と Node の CI を ② に移す。デプロイは todo に残す
4. 似たデプロイが2つ以上になったら、③ の共通化を検討する
