# ローカルインストールの注意点
* テストディレクトリに移動する。
* npm install cypress --save-dev  
※--save-devはなからず指定し、テストすべきローカルディレクトリにインストールすること


# CI/CDに組み込む場合の注意点
* uses: cypress-io/github-action@v4 を指定すること。
* with:での指定の注意点
``
        with:
          wait-on: "http://localhost:5010"
          working-directory: tests_e2e
          browser: chrome
``
