# PERL - 開発環境での Perl の設定

## 公式サイト

Perl

    http://www.perl.org/

plenv(Perlバージョン管理)

    https://github.com/tokuhirom/plenv

## plenv バージョン管理

システムの Perl は使わず開発用にインストール

plenv がインストールされているか確認

    plenv --version
    plenv 2.1.1-9-g26dbef7

plenv がインストールされてなければインストール

公式サイト

    https://github.com/tokuhirom/plenv

参考サイト

    http://www.omakase.org/perl/plenv.html
    http://blog.papix.net/entry/2013/06/04/081554
    http://perldoc.jp/docs/articles/github.com/tokuhirom/plenv/blob/master/README.md

インストール

    git clone git://github.com/tokuhirom/plenv.git ~/.plenv

    echo 'export PATH="$HOME/.plenv/bin:$PATH"' >> ~/.bash_profile

    echo 'eval "$(plenv init -)"' >> ~/.bash_profile

    exec $SHELL -l

    git clone git://github.com/tokuhirom/Perl-Build.git ~/.plenv/plugins/perl-build/

Perl インストール

今回は 5.20.2 をインストール

    plenv install 5.20.2

仕上げ

    plenv rehash

システム Perl から plenv でインストールした Perl に変更

    plenv global 5.20.2

確認

    plenv versions
      system
    * 5.20.2 (set by /Users/yk/.plenv/version)

cpanm をインストール

    plenv install-cpanm

確認

    which cpanm
    /Users/yk/.plenv/shims/cpanm

## モジュール追加

Carton (cpan モジュールを管理)

    cpanm Carton

参考

    https://metacpan.org/pod/Carton

確認

    carton -v
    carton v1.0.12

Perl::Tidy (ソースコードの整形)

    cpanm Perl::Tidy

参考

    https://metacpan.org/pod/Perl::Tidy

確認

    perltidy -v
    This is perltidy, v20140711

    Copyright 2000-2014, Steve Hancock

    Perltidy is free software and may be copied under the terms of the GNU
    General Public License, which is included in the distribution files.

    Complete documentation for perltidy can be found using 'man perltidy'
    or on the internet at http://perltidy.sourceforge.net.
