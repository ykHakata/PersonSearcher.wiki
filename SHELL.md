# SHELL - bash

## 設定ファイル

今回は bash_profile のみを設定ファイルにしておく

自身のホームディレクトリ直下に .bash_profile が存在しない場合は新規に作成

任意のテキストエディッタで記述

    subl ~/.bash_profile

記述例

    # 設定ファイルは .bash_prolile のみ

    # emacs モードでの検索 CTRL + S を有効
    stty stop undef

    # 履歴を拡張
    # HISTSIZE 履歴リストサイズ(キャッシュされるサイズ)
    export HISTSIZE=10000

    # HISTFILESIZE 履歴ファイルサイズ(デフォルト .bash_history)
    export HISTFILESIZE=10000

    # ignoredups ひとつ前の入力コマンドと重複する履歴リストは保存しない
    # export HISTCONTROL=ignoredups

    # ignorespace スペース始まりのコマンドラインは履歴リストに残さない
    # export HISTCONTROL=ignorespace

    # ignoredups & ignorespace 両方を適用
    # export HISTCONTROL=ignoreboth

    # erasedups 入力したコマンドと重複するものを履歴リストから削除、保存
    # .bash_history に保存される際、上書きでなく追記
    # export HISTCONTROL=erasedups

    # ignorespace:erasedups ( : でつなぐと両方有効)
    export HISTCONTROL=ignorespace:erasedups

    # perl バーション管理 plenv (perlbrew は使用しない)
    export PATH="$HOME/.plenv/bin:$PATH"
    eval "$(plenv init -)"

    # 汎用的な実行ファイルを置く場所
    export PATH="$HOME/bin:$PATH"

    # git のテキスト補完を有効
    source ~/.git-completion.bash
