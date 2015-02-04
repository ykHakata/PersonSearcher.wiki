# PACKAGE - Homebrew

## Homebrew インストールから設定

### 本体のインストール

公式サイト

    http://brew.sh/index_ja.html

インストールコマンド

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

    which brew
    /usr/local/bin/brew

    brew --version
    0.9.5

インストールがうまくいかない時は、xcode が正しくインストールされているか確認

参考

    https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md

brew コマンドが効かない場合はパスが正しく設定されていない場合がある

パスの確認方法

    env
    (各環境変数がみれる)

    echo $PATH
    (環境変数 PATH)

    cat /etc/paths
    (PATH の中身を設定している場所)

どれにもない場合は下記に追記

    ~/.bash_profile

    PATH="/usr/local/bin:"$PATH
    export PATH

### 初期設定

最新の状態にアップグレードしておく

本体のアップデート

    brew update

### コマンド

インスール済みアプリのバージョンと、インストール可能な最新バージョン確認

    brew outdated

インストール済みアプリ全てを最新にアップグレード

    brew upgrade

特定のアプリを最新にアップグレード ($FORMULA = アプリの名前)

    brew upgrade $FORMULA

アプリのアップグレードをさせない設定

    brew pin $FORMULA

アプリのアップグレードをさせない設定を解除

    brew uppin $FORMULA
