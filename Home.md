# 覚書

本家

[CyberAgent/node-easymock](https://github.com/CyberAgent/node-easymock)

## 基本的な使い方

APIのパス構造と同じ形でレスポンス用のjsonファイルを配置する方式。  
ファイル名の末尾にHTTP Method名を設定する(hoge_get.jsonなど)。

例）

APIリクエストとフォルダ構成のマッピング例

```
users
  ├ _get.json             # GET users/ 
  ├ _post.json            # POST users/
  └ 0
    └ prodfile_get.json   # GET users/0/profile
```

## Tips

### URLルーティング

`users/:userid`の様なAPIの場合、上のやり方では`userid`の部分がフォルダ固定となる。  
できれば可変としたい。その場合、まず`config.json`に`routes`の設定をした上で、ファイル名の先頭に`URLパラメータ名`を付与すると実現できる。

__config.json__
```
{
  "routes": [
    "/users/:userid"
  ]
}
```

```
users
  └ userid_get.json             # GET users/0, users/1 とか 
```

`userid_get.json`の中身で、次のようにすることで、`userid`をレスポンスに含めることができる。

__userid_get.json__
```
{
  "id": #{userid},
  "name": "Alice"
}
```

### JSONデータモデル

できれば、API内でJSONデータモデルを作成して使いまわしたい。

`Templates`という仕組みがあり、これを利用することで同様のことが可能。  
`_template`フォルダを作成して、直下にデータモデルとして再利用したいJSONファイルを置く。

```
├ _template
|  └ User.json                   # Userデータモデル
└ users
   └ userid_get.json             # GET users/0, users/1 とか 
```

データモデルをレスポンス用のJSONファイルから利用する場合、次のように記述する。

__userid_get.json__
```
"{{User}}"
```

