# Mac環境メモ

## ハードウェア
- **機種**: MacBook Pro (Mac17,2)
- **チップ**: Apple M5
- **メモリ**: 32 GB
- **OS**: macOS 26.5.1 (Build 25F80)

---

## パッケージ (brewでインストール)

### Formula
- **eza** — lsの代替コマンド（旧: exa → ezaに移行）
- **atuin** — 履歴検索ツール（旧: pecoから変更）
- **fzf** — ファジーファインダー
- **ripgrep** — 高速grep
- **tmux** — ターミナルマルチプレクサ
- **zellij** — ターミナルマルチプレクサ（tmuxの代替候補）
- **rsync** — ファイル同期
- **pyenv** — Pythonバージョン管理
- **pyenv-virtualenv** — pyenv用仮想環境
- **vim** — テキストエディタ
- **sshpass** — SSH自動認証
- **node** — Node.js
- **zsh-completions** — ZSH補完強化
- **starship** — クロスシェル対応プロンプト（vcs_infoカスタムプロンプトから移行）
- **gh** — GitHub CLI
- **openconnect** — VPN クライアント
- **gnmic** — gNMI クライアント
- **uv** — 高速Python パッケージマネージャー

### Cask（GUIアプリ）
- **bitwarden** — パスワードマネージャー
- **clipy** — クリップボード管理
- **docker-desktop** — Docker（旧: LimaからDocker Desktopに変更）
- **drawio** — ダイアグラム作成
- **font-meslo-lg-nerd-font** — Nerd Font（アイコン対応フォント）
- **ftdi-vcp-driver** — FTDIシリアルドライバ
- **keka** — 解凍・圧縮
- **postman** — API クライアント
- **prolific-pl2303** — USBシリアルドライバ
- **raycast** — ランチャー
- **android-platform-tools** — ADB等Androidツール
- **ghostty** — ターミナルエミュレータ
- **zed** — コードエディタ

---

## ZSH設定

### 環境変数
```zsh
export LANG=ja_JP.UTF-8
export VISUAL="vim"
export EZA_COLORS='di=94;1:ln=96;1:ex=92;1:fi=97;1:ro=97:ow=95:da=37:si=93;1:ur=90:gr=90:pm=90'
export RIPGREP_CONFIG_PATH="$HOME/.config/ripgrep/config"
export PYENV_ROOT="$HOME/.pyenv"
```

### エイリアス
```zsh
alias ll='eza --icons -la --group-directories-first'
alias la='eza --icons -a'
alias lt='eza --icons -T -L 2'
alias vi='vim'
alias cds="cd /Users/ashimazaki/dev/my-scripts"
alias rsyncp='/opt/homebrew/bin/rsync -aAXN --info=progress2 --partial-dir=.rsync-partial'
alias sshf='ssh "$(grep -E "^Host " ~/.ssh/config | awk "{print \$2}" | grep -v "[*]" | fzf)"'
```

### 履歴設定
```zsh
HISTFILE=~/.zsh_history
HISTSIZE=100000
SAVEHIST=1000000
setopt hist_ignore_dups
setopt hist_ignore_all_dups
setopt hist_reduce_blanks
setopt share_history
setopt inc_append_history
setopt extended_history
```

### 補完設定
```zsh
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Z}'   # 大文字小文字を区別しない
setopt list_packed
```

### シンタックスハイライト
```zsh
# brew install zsh-syntax-highlighting
source "${BREW_PREFIX}/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh"
```

### atuin（履歴検索）
旧: peco → atuin に変更
```zsh
# brew install atuin
eval "$(atuin init zsh)"
```
- Ctrl+R で履歴検索（atuinが自動でバインド）

### プロンプト（Starship）
旧: vcs_info カスタムプロンプト → Starship に移行
```zsh
# brew install starship
# iTerm2 では専用設定ファイルを使用
if [ "$TERM_PROGRAM" = "iTerm.app" ]; then
  export STARSHIP_CONFIG="$HOME/.config/starship-iterm.toml"
fi
eval "$(starship init zsh)"
```

### シェル動作オプション
```zsh
setopt correct       # コマンドスペル修正
setopt no_beep
REPORTTIME=5         # 5秒超のコマンドは実行時間を表示
DIRSTACKSIZE=100
setopt AUTO_PUSHD    # cd を pushd として動作
```

### iTerm2連携
```zsh
[[ -r "${HOME}/.iterm2_shell_integration.zsh" ]] && source "${HOME}/.iterm2_shell_integration.zsh"
```

---

## Docker環境
- **Docker Desktop** を使用（旧: Lima → Docker Desktopに変更）
- 補完設定:
```zsh
fpath=(~/.docker/completions $fpath)
```

---

## Python環境
- **pyenv** でバージョン管理
- **pyenv-virtualenv** で仮想環境管理
```zsh
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

---

## Google Cloud SDK（任意）
- `~/Downloads/google-cloud-sdk/` に配置
```zsh
source "${HOME}/Downloads/google-cloud-sdk/path.zsh.inc"
source "${HOME}/Downloads/google-cloud-sdk/completion.zsh.inc"
```
