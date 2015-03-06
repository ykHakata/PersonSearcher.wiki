# COMMAND - 各種コマンド

## WEBフレームワークを起動するコマンド

    MOJO_MODE=development carton exec -- morbo script/person_searcher

## テストコードを実行するコマンド

    carton exec -- script/person_searcher test -v

## モジュールをインストールする(新規)

    carton install

## モジュールをインストールする(インストール履歴 cpanfile.snapshot から復元)

    carton install --deployment
