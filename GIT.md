# GIT - git

## 公式サイト

    http://git-scm.com

## 初期設定

インストール状態の確認

ターミナル

    which git
    /usr/local/bin/git

    git --version
    git version 1.9.1

MacOS, Linux 系のPCには通常インストールされているがインストールする場合

git 公式サイトもしくは homebrew などでインストール

自身のユーザーディレクトリ直下に下記のファイルがあるか確認

    ls -al ~/

    ....
    -rw-r--r--    1 yk    staff    366  2  9 23:38 .gitconfig
    ....

存在しない場合は作成

    touch .gitconfig

テキストエディタで書きを追記、保存

GITNAME のところはgit利用する名前(アルファベットで)

MAIL のところはEメールアドレス

    [user]
        name = GITNAME
        email = MAIL
    [color]
        ui = auto

保存

## git コマンド入力補完

自身のユーザーディレクトリ直下に下記のファイルがあるか確認

    ls -al ~/

    ....
    -rw-r--r--    1 yk    staff  54528  7 27  2014 .git-completion.bash
    ....

存在しない場合はコピー

Homebrew でインストールしている場合

    /usr/local/Cellar/git/1.9.1/etc/bash_completion.d/git-completion.bash

システム(MacOSX)の場合

    /Applications/Xcode.app/Contents/Developer/usr/share/git-core/git-completion.bash

    もしくは

    /Library/Developer/CommandLineTools/usr/share/git-core/git-completion.bash

自身のユーザーディレクトリ直下にコピー

    cp ... (上記いずれかのパス) ~/.git-completion.bash

.bash_profile にパスを通しておく

    echo 'source ~/.git-completion.bash' >> ~/.bash_profile

ファイルの場所がはっきりわからない場合は検索

    sudo find / -name git-completion.bash

見つけられない場合はダウンロード

    https://github.com/git/git/blob/master/contrib/completion/git-completion.bash

    ページの右上の Raw ボタンを右クリック(control + クリック)してダウンロード
