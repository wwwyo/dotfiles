# dotfiles

個人用の dotfiles リポジトリ。[chezmoi](https://www.chezmoi.io/) で管理する。macOS と Linux（Omarchy 等）の両対応。

## セットアップ手順

1. dotfiles を canonical path へ clone

   ```bash
   git clone <repository-url> ~/src/github.com/wwwyo/dotfiles
   ```

2. chezmoi をインストール。macOS は brew（未導入なら先に [Homebrew](https://brew.sh) を入れる。以降は `brew bundle` が面倒を見る）、Linux/Omarchy は pacman

   ```bash
   # macOS
   brew install chezmoi
   # Omarchy（Arch）
   sudo pacman -S chezmoi
   ```

3. init + apply

   ```bash
   chezmoi init --source ~/src/github.com/wwwyo/dotfiles
   chezmoi apply -v
   ```

   `chezmoi init` が `~/.config/chezmoi/chezmoi.toml` を生成する（`home/.chezmoi.toml.tmpl` から。`sourceDir` と `mode = "symlink"` が書き込まれる）。apply は次の処理を行う。

   - `home/` 配下のファイルを `~/` へ配置（基本は source への symlink。template / executable は実ファイル）
   - `run_once_10-install` で環境構築（darwin: brew bundle + duti + defaults + mise 導入 + mise install / linux: mise 導入（無ければ）+ mise install）。mise 本体の入れ方は下の「mise 本体」
   - `run_once_after_15-migrate-legacy-links` で旧 link.sh 時代の whole-dir link 先に残った repo 管理外ファイル（`~/.config/mise/conf.d/local.toml` 等）を新しい dir へ移行
   - `run_after_20-link-repodirs` で repo 内 dir の symlink（`.agents`, `.claude/*`, `.codex/*` 等）を張る

   **apply は main checkout（canonical path）から実行すること**。worktree から apply すると link 先が worktree 内を指し、worktree 削除で壊れる。

   age 復号鍵、SSH 秘密鍵、ユーザーデータは自動移行しない。Mac を移行する場合は [MIGRATION.md](MIGRATION.md) の手順に従う。

   macshot は起動後、**Settings → General → Settings Backup → Import Settings…** で [scripts/macshot-settings.json](scripts/macshot-settings.json) を選び、確認して再起動する。

### mise 本体

mise は公式推奨の [mise.run](https://mise.jdx.dev/installing-mise.html#mise-run)（公式 release binary）で `~/.local/bin/mise` に入れる。Homebrew の formula は使わない。公式が「1 台に 1 つの入れ方」を求めているためで、Homebrew 版は独自設定の build で release より遅れる。実際に、TLS 1.2 までしか話せない build のせいで npm 系 tool の provenance 検証が通らなくなったことがある（jdx/mise#16409）。

- 導入: `run_once_10-install` が `curl -fsSL https://mise.run | MISE_SELF_UPDATE_MINIMUM_RELEASE_AGE=7d sh` を実行する。公開から 7 日経っていない release は選ばない。Homebrew 版が残っていれば外す
- 更新: global config の `[settings.self_update] auto = true` で、mise が 7 日ごとに新しい release を確認して自分を更新する。`minimum_release_age = "7d"` が self-update にも効くので、7 日経っていない release は入らない。手動なら `mise self-update`
- shell: `~/.local/bin` は `.zprofile` と `.zsh/01-exports.zsh` で PATH に入っていて、`.zsh/02-plugins.zsh` が `mise activate zsh` を実行する
- 確認: `command -v mise` が `~/.local/bin/mise` を指し、`mise doctor` が通ること

既存の Mac で Homebrew 版から移すときは、次を実行する（`chezmoi apply` でも `run_once_10-install` の中身が変わったので同じことが走る）。

```bash
curl -fsSL https://mise.run | MISE_SELF_UPDATE_MINIMUM_RELEASE_AGE=7d sh
brew uninstall --formula mise
exec zsh -l
command -v mise   # ~/.local/bin/mise
mise install
```

### GitHub CLI 拡張

`gh-secure` はプロジェクトごとではなく、ユーザー単位で一度インストールする。`gh` は mise 管理のものを使い、拡張は 7 日以上経過した commit（2026-09-14 の版）に固定する。

```bash
mise exec -- gh extension install GitHubSecurityLab/gh-secure --pin 42c928f94b61caae03774d2436b897a1d04fff20
mise exec -- gh secure --version
```

## 構造

```
.chezmoiroot        # "home" — chezmoi の source root を home/ に指定
home/               # chezmoi source state（~/ へ deploy されるもの）
  dot_gitconfig     # → ~/.gitconfig
  dot_config/       # → ~/.config/
  dot_claude/       # → ~/.claude/（file entry のみ。dir は link script 側）
  Library/          # → ~/Library/（macOS only）
  run_once_*        # apply 時に1度だけ走る install script
  run_after_*       # apply 後に走る dir link script
.agents/ .claude/ .codex/ .pi/   # chezmoi 管理外。run_after script が dir 丸ごと symlink
scripts/ docs/ tests/            # repo 内部ファイル（deploy されない）
```

### 命名規則（chezmoi）

- `dot_foo` → `~/.foo`、`private_` → 権限 0600、`executable_` → +x、`symlink_` → symlink、`*.tmpl` → template 評価
- `home/dot_local/bin/` → `~/.local/bin/`（PATH 上）。vendored な CLI は `executable_` 付きでここに置く。単一 skill からしか呼ばれない script はここではなく `<skill_dir>/scripts/` に置く
- OS 分岐は `{{ if eq .chezmoi.os "darwin" }}`（`.tmpl` ファイル or `.chezmoiignore`）で行う
- `.chezmoiignore` で deploy 対象外を指定（macOS 専用 entry の linux 無効化、dir link 対象の除外）

### dir 単位リンク（chezmoi 管理外）

以下は `run_after_20-link-repodirs.sh.tmpl` が repo 内 dir へ symlink を張る（理由は `.chezmoiignore` 冒頭）:

- `.agents` — 共有 hook・scheduled task・MCP 設定と、Orca が配って自動更新する skill（`.agents/skills`）。共有 skill の本体は [wwwyo/skills](https://github.com/wwwyo/skills) が持ち、各 agent へ plugin で配る
- `.claude/{skills,agents}` / `home/dot_claude/hooks` — 同上 + repo 内相対 symlink（`skills/*` → `../../.agents/`）+ executable script
- `.agents/scheduled-tasks` → `~/.claude/scheduled-tasks` — Orca automation の手順書置き場。repo 内の `.claude/scheduled-tasks` は旧パスの互換 symlink
- `.codex/{rules,scripts,hooks,automations,skills}` / `.pi/agent/extensions` — 同上
- `home/dot_config/{git/hooks,mise/tasks}` — executable を含むため per-file symlink 不可
- `~/src/github.com/wwwyo/skills/plugins/*/skills/<name>` → `~/.config/devin/skills/<name>` — plugin を読まない Devin 向けに skill ごとに張る（repo 外を指す唯一の link。checkout が無ければ skip）

## 新しいファイルを追加する方法

- **`~/` に置きたい file**: `home/` 配下に `dot_` 命名で追加 → `chezmoi apply`
- **実行ファイル / runtime が書き込む dir**: 該当 dir が dir link 対象なら repo 内に置くだけ（`chezmoi apply` 不要）。新しい dir link 対象を足す場合は `run_after_20-link-repodirs.sh.tmpl` に `link_dir` 行を追加
- **OS 依存の中身**: shell script は `[[ "$OSTYPE" == darwin* ]]` で分岐。JSON/TOML は `.tmpl` 化して `{{ if eq .chezmoi.os }}` で分岐

## 注意事項

- 既存のファイルは chezmoi が検出する（`chezmoi apply` で上書きされる前に `chezmoi diff` で確認推奨）
- `.ssh/config` のみ管理対象。SSH 鍵や `~/.ssh/config.local`（マシン固有の Host）などの機密ファイルは対象外
- Codex の共通設定は `home/.chezmoitemplates/codex-base.toml.tmpl`。`~/.codex/config.toml` は実ファイルで、apply は共通設定だけを更新する。repo trust・hook 承認履歴・PC 固有の plugin 配置先などはローカルに保持され、repo には同期されない。`~/.codex/hooks.json` は引き続き template から配置する。
- Pi の sandbox は 2026-10-27 に廃止した（`pi-sandbox` package と `sandbox.json` を削除）。理由と再導入時の前提は [dev-env の pi reference](.agents/skills/dev-env/references/pi.md) にある。
- Pi の `settings.json` も同じ方式。`home/.chezmoitemplates/pi-settings-base.json` を `private_settings.json.tmpl` が `~` 側と合成する実ファイルで、pi が TUI から書き戻す既定 model・theme などはローカルに残り repo を汚さない。
- `~/.claude/settings.json` は repo への symlink なので書き戻しが `git status` に出る。Devin の `~/.config/devin/config.json` は template から作る実ファイルで、承認や個人設定はローカルに保持する。Devin の Orca hook は PC ごとの home directory から描画する。
- mise の age 復号鍵は macOS では Keychain（`service=mise-age-key`）、それ以外では gitignore 済みの `~/.config/mise/age.txt` から読む（`home/dot_zsh/01-exports.zsh`）。鍵ファイル自体は repo に置かず、password manager 等の別経路で持ってくる

設定の分離・新規セットアップ・再 apply・hook の可搬性は、chezmoi と Python がある環境で `python3 tests/agent-config-local-state.py` により確認できる。
