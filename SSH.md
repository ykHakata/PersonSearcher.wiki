# SSH - OpenSSH

## 公式サイト

    http://www.openssh.com

## 初期設定

インストール状態の確認

ターミナル

    which ssh
    /usr/bin/ssh

    ssh -V
    OpenSSH_6.2p2, OSSLShim 0.9.8r 8 Dec 2011

MacOS, Linux 系のPCには通常インストールされているがインストールする場合

OpenSSH 公式サイトもしくは homebrew などでインストール

自身のユーザーディレクトリ直下に下記のディレクトリがあるか確認

    ls -al ~/

    ....
    drwx------   5 yk    staff    170  9  9 23:14 .ssh
    ...

存在しない場合は作成

    mkdir ~/.ssh
    chmod 700 ~/.ssh

すでに鍵が作成されている場合、設定ファイルの確認

    ls -al ~/.ssh

    ...
    -rw-------   1 yk  staff  1675  8 15  2014 id_rsa
    -rw-------   1 yk  staff   401  8 15  2014 id_rsa.pub
    ...

鍵(id_rsa)が存在しない場合は鍵を作成(identity)

ssh的にはidentityとは秘密鍵、公開鍵を指す

    ssh-keygen -t rsa

-t オプションで rsa を指定、鍵の種類は dsa か rsa が存在

    ssh-keygen -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key (/Users/yk/.ssh/id_rsa):

ユーザーディレクトリ直下 ~/.ssh/id_rsa 秘密鍵が作成、ここで Enter キー押す

    Enter passphrase (empty for no passphrase):

鍵の利用するときのパスフレーズ登録、今回は登録しないのでそのまま Enter キー

    Enter same passphrase again:

もう一度同じことを聞いてくるのでここでもそのまま Enter キー

    Your identification has been saved in /Users/yk/.ssh/id_rsa.
    Your public key has been saved in /Users/yk/.ssh/id_rsa.pub.

秘密鍵 ~/.ssh/id_rsa 公開鍵 ~/.ssh/id_rsa.pub

    The key fingerprint is:
    4a: ... :26 ... .local
    The key's randomart image is:
    +--[ RSA 2048]----+
    |      .o.+E =+   |
    ...

上記のような出力がされて鍵が作られる

公開鍵を github に登録

    cat ~/.ssh/id_rsa.pub
    ssh-rsa AAA  ...... .local

github サイト側

    上記の用に長い公開鍵の内容が表示されるので、最初から最後までコピー
    自身の github サイトの右上の歯車アイコンクリック
    左側の Personal settings の中の SSH keys をクリック
    Add SSH key をクリックし Title に mac_sshkey と入力(Titleは好きな言葉でもよい)
    key のところにコピーした id_rsa.pub の中身を貼り付け
    Add key ボタンをクリックして登録

設定ファイル config の作成

    touch ~/.ssh/config

任意のテキストエディタで下記のように記述

    subl ~/.ssh/config

    Host github.com
      User git
      Hostname github.com
      IdentityFile ~/.ssh/id_rsa

    解説--
    Host (セクション名、今回はgithubを利用なので、github.com )
    User (接続先のユーザー名、今回は git)
    Hostname (接続先のホスト名、今回は github.com)
    IdentityFile (参照する秘密鍵)

Host は任意の言葉で良いが、git clone 時に面倒な事になるので github.com にする

github との ssh 接続テスト

    ssh github.com
    PTY allocation request failed on channel 0
    Hi ykHakata! You've successfully authenticated, but GitHub does not provide shell access.
    Connection to github.com closed.

このようなメッセージがでれば接続成功

今回は鍵の名前を変更せず id_rsa なので、config ファイルがなくとも下記の用にすれば接続は可能

    ssh -T git@github.com
    Hi ykHakata! You've successfully authenticated, but GitHub does not provide shell access.
