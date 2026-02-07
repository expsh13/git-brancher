# git-brancher 仕様まとめ

## 概要
`git-brancher` は **git のブランチ作成を支援する CLI ツール**。  
ブランチ命名を強制するのではなく、**プロジェクトごとのルールに基づいて対話的に作成を補助**する。

---

## 基本思想（重要）

- **ツールは汎用・中立**
- **ルールはプロジェクトに属する**
- ツール本体には業務・チーム固有ルールを埋め込まない
- 設定ファイルによって挙動を切り替える

eslint / prettier / commitlint と同じ思想。

---

## ツール名

- リポジトリ名 / 実行ファイル名：**`git-brancher`**
- 将来的に `git brancher` サブコマンドとして使える命名

---

## CLI 体験（対話フロー）

1. **チェックアウト元ブランチを一覧表示**
   - `local` と `origin/*` を両方表示する
   - 入力と同時に候補が絞り込まれる（inquire 系のフィルタ）
2. **作成するブランチ種別を選択**
   - プロジェクトのルール（設定ファイル）に従って表示
3. **テンプレートを表示して入力**
   - 例: `release/{input}`
   - `{input}` 部分のみユーザー入力
   - 単一入力前提（必要ならスラッシュを含めて入力できる）
4. **最終ブランチ名を表示して確認**
   - `y/n` で実行可否
5. **ブランチ作成**

---

## 画面イメージ（CLI）

```text
git-brancher

Select base branch (type to filter):
> main
  develop
  feature/login
  release/1.2.0

Select branch type:
> feature
  bugfix
  hotfix
  release

Template:
  release/{input}

Enter input:
> 1.0/bug

Final branch name:
  release/1.0/bug

Create branch? (y/N): y
✅ Branch created.
```

---

## 設定ファイル

- 形式：**TOML**（一般的で扱いやすく、Rust との相性が良い）
- ルール選択時の色指定に対応する（指定がなければデフォルト）
  - 色指定は **色名のみ** を許容（hex などの RGB 指定は当面非対応）
  - 許容色: `default`, `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `gray`
  - 許容色以外が指定された場合は **警告を表示してデフォルトにフォールバック**
  - 設定ファイルが読み込めない場合は **エラーを表示して終了**
  - ベースブランチ禁止ルールに対応する（glob パターン）
  - glob は `*`（任意の文字列）と `?`（任意の1文字）のみをサポートする
  - 色名は **小文字化して評価**する
  - 空文字や未指定の場合は **`default` 扱い**とする

### 例（案A: シンプル）

```toml
# .git-brancher.toml
disallow_base = ["release/*", "hotfix/*"]

[branch_types.feature]
label = "feature"
template = "feature/{input}"
color = "blue"

[branch_types.bugfix]
label = "bugfix"
template = "bugfix/{input}"
color = "red"

[branch_types.release]
label = "release"
template = "release/{input}"
color = "default"
```

---

## 設定ファイルの探索

- カレントディレクトリから上位へ遡って `.git-brancher.toml` を探索
- 見つからない場合は **未設定モード** で終了

### 未設定モードの挙動

- ブランチ種別がないため、**設定ファイル作成を促して終了**する
  - 例: `Config not found. Please create .git-brancher.toml to define branch types.`
  - 終了コードは **1** を返す

---

## 検索・選択 UI 方針

- 外部依存を避けるため **inquire 系の選択 UI** を採用
- `fzf` 依存は当面しない

---

## 実行前の前提チェック

- Git リポジトリ外で実行された場合は **エラーを表示して終了**する

### 判定例

```bash
git rev-parse --is-inside-work-tree
```

---

## ブランチ一覧の取得方法

- `git for-each-ref` を用いてブランチ一覧を取得する
- 対象は **ローカルブランチ** と **`origin/*` のリモートブランチ**
- `origin/HEAD` のようなシンボリック参照は除外する
  - 除外条件は **表示名が `origin/HEAD` のもの**
- `disallow_base` に一致するブランチは **一覧に表示するが無効化**する（glob 判定）
  - glob 判定対象は **表示名（`refname:short`）**
  - 無効なブランチは **グレー表示**で区別する
  - 選択された場合は **理由メッセージを表示**し、Enter で一覧に戻して再選択させる
  - 念のため、選択確定時にも `disallow_base` に一致していないか再チェックする
- リモートブランチは `origin/*` の表示のまま選択する（正規化しない）
  - ベース指定は **選択した表示名をそのまま使う**（`origin/` を重ねて付与しない）
  - 例: `origin/foo` を選んだ場合は `git switch -c <new> origin/foo`
  - リモート参照が存在しない場合は Git のエラーを表示して終了する
- **現在のブランチ**は一覧の先頭に固定表示し、**`*` を付けて緑色で強調**する（`git branch` の表示イメージ）
  - 現在ブランチの取得は `git symbolic-ref --quiet --short HEAD` を使用する
  - detached HEAD の場合は先頭ハイライトなしで続行する
  - 現在ブランチが `disallow_base` に一致する場合は **先頭固定は維持**し、**`*` を付けた上でグレー表示**で無効化する
- それ以外の一覧は **名前順（`refname` ソート）**で安定表示する

### 取得例（ソートあり）

```bash
git for-each-ref --sort=refname --format='%(refname:short)' refs/heads refs/remotes/origin
```

---

## 入力の扱い（注意事項）

- `{input}` は単一入力だが、スラッシュを含めた文字列を許容
  - 例: `release/{input}` + `1.0/bug` → `release/1.0/bug`
- `{input}` は **前後の空白をトリム**する
- トリム後に空文字の場合は **エラーとして再入力**させる
- Git のブランチ名規則に反する文字列はエラーとする（バリデーション必須）

### バリデーション方針

- `git check-ref-format --branch <branch-name>` で **最終ブランチ名** を検証する
- 失敗した場合は理由を表示して再入力させる
- 既存ブランチ名と衝突する場合はエラーとする（上書きしない）

### 既存ブランチ衝突チェック例

```bash
git show-ref --verify --quiet refs/heads/<branch-name>
```

- 衝突チェックは **ローカル（`refs/heads/*`）のみ** とし、リモートの同名は許容する

---

## ブランチ作成コマンド仕様

### 方針

- 選択した「チェックアウト元ブランチ」から新規ブランチを作成してチェックアウトする
- 作成前に最終名を表示し、ユーザー確認後に実行する
- 作業ツリーの事前チェックは行わず、Git の判定に従い、失敗時はエラーを表示する
- 基本は `git switch` を使用し、使用不可の場合のみ `git checkout` にフォールバックする

### 実行コマンド（基本）

```bash
git switch -c <new-branch> <base-branch>
```

### 代替（古い Git 向け）

```bash
git checkout -b <new-branch> <base-branch>
```

### 互換判定

- `git switch -h` が成功するかで判定する

---

## CLI オプション

- 当面は **対話型のみ** とし、追加オプションは持たない

---

## メッセージ表示

- エラーメッセージは **赤色**で表示する
