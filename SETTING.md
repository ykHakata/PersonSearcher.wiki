# SETTING - 環境設定資料

## 作業PC

MacOSX もしくは Linux などの UNIXベースのPC

ターミナルを立ち上げ下記を確認

    which ssh
    /usr/bin/ssh

    ssh -V
    OpenSSH_6.2p2, OSSLShim 0.9.8r 8 Dec 2011

    which git
    /usr/local/bin/git

    git --version
    git version 1.9.1

git のセットアップは [GIT](GIT) ページ参照

MacOSでの環境構築は下記を参照

    http://qiita.com/b4b4r07/items/6efebc2f3d1cbbd393fc
    http://brew.sh/index_ja.html

OS のセットアップは [SYSTEM](SYSTEM) ページ参照

## 作業場所

作業場所を確定する

作業をするためのディレクトリ

    ~/sandbox

ユーザーで利用するコマンドの実行ファイルをおくディレクトリ

    ~/bin

存在しない場合は作成

    mkdir ~/sandbox

    mkdir ~/bin

SublimeText3 でプロジェクトに設定しておく

プロジェクト設定のセットアップは [EDITOR](EDITOR) ページ参照

すでに Dropbox を活用している人は sandbox のかわりに利用する方法もあり

Dropboxに関する情報は下記参照

    https://www.dropbox.com/

## テキストエディタ

SublimeText3 を使用する

SublimeText3 のセットアップは [EDITOR](EDITOR) ページ参照

## 案件の名前

名前のつけ方は統一感を出しておく
基本的にファイル、ディレクトリ名はアルファベット、英語表記にする事

人名検索をおこなうWEBアプリケーションなので案件名は

PersonSearcher

## github

githubアカウント取得

githubに関する情報は下記参照

    https://help.github.com

github 設定の際に ssh の設定も行う

ssh のセットアップは [SSH](SSH) ページ参照

新規リポジトリ作成

リポジトリ名: PersonSearcher

README.mdも作成

リポジトリをクローン

    cd ~/sandbox
    git clone git@github.com:ykHakata/PersonSearcher.git

状況を見やすくするため SourceTree 活用

SourceTree のインストールは [SYSTEM](SYSTEM) ページ参照

SourceTree に 関する情報は下記参照

    https://www.atlassian.com/ja/software/sourcetree/overview

## 作業環境

作業用の Perl をインストール

Perl のセットアップは [PERL](PERL) ページ参照

bash シェルの設定を確認

bash のセットアップは [SHELL](SHELL) ページ参照

## 作業ディレクトリ内を構築

作業ディレクトリに移動

    cd ~/sandbox/PersonSearcher

plenvを使いディレクトリで使用するPerlバージョンを指定

    plenv local 5.20.2
    cat .perl-version
    5.20.2

cartonを使用してWEBフレームワークMojoliciousをインストール

    touch cpanfile

cpanfile にインストールしたい Mojolicious を記述

    subl cpanfile

記述例

    requires 'Mojolicious', '== 6.05';

インストール実行

    carton install

cpanfileの書き方(例)

    requires 'Module::Name';
    requires 'Module::Name', 'MINIMUM VERSION';
    requires 'Module::Name', '>= MINIMUM, < MAXIMUM';
    requires 'Module::Name', '== SPECIFIC VERSION';

PersonSearcher用にフレームワークを作成

carton exec をつけなければいけない事に注意

mojoコマンドででひな形作成

    carton exec -- mojo generate app PersonSearcher

PersonSearcher が person_searcher の用に変化する事に注意

ディレクトリ構造を整える

PersonSearcher内のファイル一式を移動

    mv person_searcher/* .

空ディレクトリを削除

    rmdir person_searcher

メモを取るためのファイルを作成

    touch draft.md

gitで履歴をとらないファイルを設定

隠しファイルの .gitignore に設定するディレクトリ名、ファイル名を指定

    touch .gitignore

カートンでインストールしたモジュール一式

    echo local/ >> .gitignore

ログファイル一式

    echo log/ >> .gitignore

下書きのファイル draft.md

    echo draft.md >> .gitignore
