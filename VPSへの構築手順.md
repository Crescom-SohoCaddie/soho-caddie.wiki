# VPSへのsoho-caddie構築手順
カゴヤVPSを例にして構築手順を残す。
## カゴヤVPS管理画面
- カゴヤVPSのインスタンス作成
   - 管理画面の「インスタンス作成」でインスタンス作成画面へ
   - OSテンプレートはとりあえずCentOSかUbuntu。Ubuntuは初めからDockerが入ったものを選択できるのでUbuntuがおすすめ。
   - ログイン用認証キーの選択or無ければ作成。
## VPSへの接続
- SSHで接続する際は「TeraTerm」などのツールを使った方が良い。無ければDL。Macの場合はTeraTermが無いようなので、ターミナルで行うっぽい。要検証。
- SSH接続
   - カゴヤVPSは鍵認証によってログインを行う。よって、TeraTermで鍵のパスを指定してログインを行う。ターミナル等でログインする場合は以下でログインできる。
      - ssh -i [鍵のパス] root@ip-adress
   - もし、上記コマンドでSSHログインできない場合、ログイン用認証キーのパーミッション変更を試してみると良い。キーファイルのあるディレクトリで以下のコマンドを打つことでキーファイルのパーミッションを変更する事ができる
      - chmod 0600 [鍵の名前]
## 環境構築
- GitHubのリポジトリCloneとブランチ切り替え
   - GitHubのリポジトリをローカルにCloneする。ルートディレクトリで以下コマンド。
      - git clone [リポジトリURL]  
        (git clone https://github.com/Crescom-SohoCaddie/soho-caddie.git)
   - ブランチがdevelopになっているので、mainに切り替える。
      - git checkout main
- DockerImageを作成する
   - Dockerfileのあるディレクトリに移動し、以下のコマンド。
      - docker build ./ -t [Image名]
- Dockerコンテナを作成する。
   - 以下のコマンドでコンテナ作成。
      - ~~docker run -d -it --name [コンテナ名] -p [ポート番号]:80 [元となるImage名]~~
   - マウントが必要なので、以下のコマンド
      - docker run -v [ホスト側パス]:[コンテナ側パス] -d -it --name [コンテナ名] -p [ポート番号]:80 [元となるイメージ名]  
        (docker run -v /root/soho-caddie/app:/app -d -it --name hogecontainer -p 80:80 hogeimage)
- コンテナに入って初期設定
   - DBのマイグレーション等を行わなければいけないので、正常にコンテナが作成できているかの確認も含めてコンテナ内部に入る。
      - docker exec -it [コンテナ名] bash  
        (docker exec -it hogecontainer bash)
   - もし、DBのスキーマが未構成な状態であれば、エントリポイント内で
      - set FLASK_APP=models.py
      - flask db init
      - flask db migrate
      - flask db upgrade
   - 初期データが無ければ、エントリポイント内で
      - python seeder_admin.py

<br>
http://[ip-adress]:[port]で接続