# VPSへのsoho-caddie構築手順
SohoCaddieをcloneしたばかりの状態だとローカルにDBファイルが無い状態なので、初期設定手順を残す。

- SohoCaddieディレクトリ内のappディレクトリへ移動
   - ``` cd app ```
- appディレクトリ内で以下のコマンドを実行
   - ``` set FLASK_APP=models.py ```　環境変数の設定
   - ``` flask db init ```　DBの初期ファイル生成（DBもこれで出来上がる）
   - ``` flask db migrate ``` DB情報の管理コード生成（DBのスキーマ定義）
   - ``` flask db upgrade ```　DB情報の管理コード実行（DBのスキーマ定義）
   
上記を実行することにより、DBファイルの生成・DBのバージョン管理ファイル類生成・DBのスキーマ定義等を自動で行ってくれる