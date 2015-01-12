# SETTING - 環境設定資料

## 作業PC

UNIXベースのPCできればMacOSXを使用すること

ターミナルを立ち上げ下記を確認

    which ssh
    /usr/bin/ssh

    ssh -V
    OpenSSH_6.2p2, OSSLShim 0.9.8r 8 Dec 2011

    which git
    /usr/local/bin/git

    git --version
    git version 1.9.1

MacOSでの環境構築は下記を参照

    open -a Safari http://qiita.com/b4b4r07/items/6efebc2f3d1cbbd393fc
    open -a Safari http://brew.sh/index_ja.html

## テキストエディタ

SublimeText3 を使用する

SublimeText3は下記を参照

    open -a Safari http://www.sublimetext.com/3
    open -a Safari http://gadget-drawer.net/2013/12/mac-sublime-text-3-japanese/

フォントなどの設定は下記を参照

    open -a Safari http://blog.sotm.jp/2014/01/10/Installing-SublimeText3-iTerm2-Ricty-on-MacOSX-109/

## 案件の名前

名前のつけ方は統一感を出しておく
基本的にファイル、ディレクトリ名はアルファベット、英語表記にする事

人名検索をおこなうWEBアプリケーションなので案件名は

PersonSearcher

## 作業場所

作業場所を確定する

    ~/Dropbox/PersonSearcher

作業場所はDropboxを活用するのが良い

Dropboxに関する情報は下記参照

    open -a Safari https://www.dropbox.com/

SublimeText3 でプロジェクトに設定しておく

    cd ~/Dropbox

    pwd
    /Users/yk/Dropbox

    touch PersonSearcher.sublime-project
    cat > PersonSearcher.sublime-project
    {
        "folders":
        [
            {
                "follow_symlinks": true,
                "path": "/Users/yk/Dropbox/PersonSearcher"
            }
        ]
    }

「contorol + d」 でcatを終了

    open PersonSearcher.sublime-project

プロジェクトなどの設定は下記を参照

    open -a Safari http://www.buildinsider.net/small/sublimetext/02
    open -a Safari https://www.sublimetext.com/docs/3/projects.html

## github

githubアカウント取得

githubに関する情報は下記参照

    open -a Safari https://help.github.com

新規リポジトリ作成

リポジトリ名: PersonSearcher

README.mdも作成

リポジトリをクローン

    cd ~/Dropbox
    git clone git@github.com:ykHakata/PersonSearcher.git

状況を見やすくするためSourcTree活用、MacOSはAppStoreからダウンロードする事

SourcTreeに関する情報は下記参照

    open -a Safari https://www.atlassian.com/ja/software/sourcetree/overview

## 作業環境

ターミナルを立ち上げ下記を確認

plenv

    plenv --version
    plenv 2.1.1-9-g26dbef7

plenvに関する情報は下記参照

    open -a Safari http://www.omakase.org/perl/plenv.html
    open -a Safari http://blog.papix.net/entry/2013/06/04/081554
    open -a Safari http://perldoc.jp/docs/articles/github.com/tokuhirom/plenv/blob/master/README.md

cpanm

    cpanm -V
    cpanm (App::cpanminus) version 1.7004 (/Users/yk/.plenv/versions/5.20.0/bin/cpanm)
    perl version 5.020000 (/Users/yk/.plenv/versions/5.20.0/bin/perl5.20.0)
    ....

Perlバージョン設定終了

    plenv versions
    * 5.20.0 (set by /Users/yk/.plenv/version)

carton

    carton -v
    carton v1.0.12

cartonについては下記参照

    open -a Safari https://metacpan.org/pod/Carton

## 作業ディレクトリ内を構築

作業ディレクトリに移動

    cd ~/Dropbox/PersonSearcher

plenvを使いディレクトリで使用するPerlバージョンを指定

    plenv local 5.20.0
    cat .perl-version
    5.20.0

cartonを使用してWEBフレームワークMojoliciousをインストール

    touch cpanfile

    cat > cpanfile
    requires 'Mojolicious', '== 5.59';

「contorol + d」 でcatを終了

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

gitで履歴をとらないファイルを設定

隠しファイルの .gitignore に設定するディレクトリ名、ファイル名を指定

    touch .gitignore

カートンでインストールしたモジュール一式

    echo local/ >> .gitignore

ログファイル一式

    echo log/ >> .gitignore
