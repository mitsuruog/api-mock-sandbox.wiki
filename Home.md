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