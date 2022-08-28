# ローカルインストールの注意点
* テストディレクトリに移動する。
* npm install cypress --save-dev  
※--save-devはなからず指定し、テストすべきローカルディレクトリにインストールすること
* .gitignoreでリポに上げたくないものを指定しておく。

グローバルインストールするとあとあと面倒になる。あくまでローカルにテスト環境を作ることが最大の注意点。

# CI/CDに組み込む場合の注意点
* uses: cypress-io/github-action@v4 を指定すること。
* with:での指定の注意点
```
with:
    wait-on: "http://localhost:5010"  <--- サーバが立ち上がるまで待つ
    working-directory: tests_e2e   <--- テストディレクトリを指定する
    browser: chrome <--- テスト対象ブラウザを指定する。
```
