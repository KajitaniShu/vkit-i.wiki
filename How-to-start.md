## 1. git の導入

`git windows/mac/ubuntu install`などで検索

## 2. yarnの導入

`yarn windows/mac/ubuntu install`などで検索する
- 検索結果の例：[Mac に yarn をインストールする方法 | ibukish Lab+](https://memoribuka-lab.com/?p=3512)

npmが入っていない場合，`npm windows/mac/ubuntu install`などで検索する
- 検索結果の例：[MacにNode.jsをインストールしてnpmを使えるようにする(Nodebrew利用) | Hirooooo’s Labo](https://hirooooo-lab.com/development/install-node/)


## 3. プロジェクトのビルド

`vkit-i`に移動してパッケージをインストール

```
cd vkit-i
```


```
yarn install
```

`vkit-i`に移動してローカルサーバーを立てる
- `yarn dev`コマンドで手元のPC上にv-kitサーバーを立てる．
- ブラウザで http://localhost:3000/ にアクセスすると，v-kitが動作する

```
cd vkit-i
yarn dev
```


