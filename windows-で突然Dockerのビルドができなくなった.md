
この記事を参考。
https://zenn.dev/hiszuk/articles/cb30071df19a1b4f8365

できたからなと思ったら、だめだった。

 > [internal] load metadata for docker.io/tiangolo/uwsgi-nginx-flask:python3.8:
------
failed to solve with frontend dockerfile.v0: failed to create LLB definition: failed to authorize: rpc error: code = Unknown desc = failed to fetch oauth token: unexpected status: 401 Unauthorized

どうも、認証でエラーのよう。

docker loginで
認証とおした。
そのあとビルド。

うまくいった。解決！！


