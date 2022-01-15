DB構成が変更（テーブルに新しくカラム追加等）された際の手順を忘れてしまうので、一応残す。

- ①ファイル変更
   - モデル一覧の編集。models.md
   - ER図の編集。soho_er.dio
   - モデルの編集。models.py
   - シーダーの編集。seeder.py
   - APIの編集。api.py これを変更しないとupdate時に更新されなくなってしまう。（重要！）

- ②マイグレーション
   - sohoweb/appディレクトリ内で、<br>

```
set FLASK_APP=models.py
flask db migrate
flask db upgrade
```

- ③一応シーダーも流す
```
python seeder.py
```