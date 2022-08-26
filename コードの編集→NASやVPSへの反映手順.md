# コードの編集→NASやVPSへの反映手順

# コード編集
## gitによるコード管理に関して
コードは整合性を取るためにgitで管理しているため、原則としてgitを使用すること
（主要ブランチ）main:リリース用ブランチ　develop:開発用ブランチ（まだ開発中で、正式に公開したくない環境）

## コード修正→push
- コード修正は必ず、ブランチを切ってから行う。基本的にはmainかdevelopからブランチを切って開発を行う事になると思うが、状況に応じてブランチの切り方は臨機応変に行う。``` 
git checkout -b [ブランチ名] ```で新しくブランチを切る事ができる。
- コードの編集が完了したら、``` git add [ステージングするファイル名等] ``` ``` git commit -m ['変更内容等のメッセージ'] ``` ``` git push origin [現在いるブランチ名] ```　でリモートリポジトリへpushできる

## プルリクエストを出す
編集したコードに異常が無いか、コントリビューター１人以上にレビューをしてもらう必要がある。そのため、プルリクエストを送る必要がある
- GitHubページのPull request タブ　→　Compare & Pull request →　修正内容等を書き、プルリクを出す（画像２枚目参照）

![image](https://user-images.githubusercontent.com/77572073/186828439-c91b2c23-80e1-4b84-8ff4-9c1708d7936d.png)

![image](https://user-images.githubusercontent.com/77572073/186829040-6b4d3f45-6f71-4b19-aa27-e69e4e65ac16.png)

## レビューOKをもらったら
レビュワーから承認を貰ったら自身でmergeを行う。mergeを行う事により、リモートリポジトリのコードが更新される。

![image](https://user-images.githubusercontent.com/77572073/186829612-c2892634-7440-4d0b-bcad-71e17aa3b8af.png)

#NASやVPSへの反映手順
- SSHでNASまたはVPSへ入る
- ``` cd [ローカルリポジトリ名] ```　マウント元のローカルリポジトリ（環境構築時にgit clone したディレクトリ）へ移動
- ``` git pull origin [対象のリモートリポジトリ名] ``` 　リモートリポジトリ（mainかdevelop）のコードをローカルリポジトリに反映。(NASやVPSのローカル環境に反映)
- ``` docker restart [コンテナ名] ```　でコンテナを再起動すると、コードの内容がコンテナ内に反映され、最新の状態になる。

## もしrestartしたことによってDBのエラー（対象カラムが見つからないなど）が出るようであれば
- ``` docker exec -it [対象コンテナ名] bash ``` でエラーが出るコンテナに入る
- 以下のコードを実行。
   - ``` set FLASK_APP=models.py ```
   - ``` flask db migrate ```
   - ``` flask db upgrade ```

![image](https://user-images.githubusercontent.com/77572073/186830989-07a798c2-0ca7-42a9-9fe3-4f57845eadcd.png)

