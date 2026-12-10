## 接続
``` 
ssh [オプション] [ログイン名@]接続先 [接続先で実行したいコマンド]
```

オプション
- -i: IDファイル名（秘密鍵ファイル）
- -l: ログインユーザー名
- -p: ポート番号

接続例
```
ssh user01@server01
```

```
ssh -l user01 server01 
```

```
ssh -i ~/.ssh/my_private_key user01@example.com
```

lsコマンド実行
```
ssh user01@example.com ls -l /path/to/directory
```

### SSH認証方式
- パスワード認証方式
- 公開鍵認証方式

## 切断
- Ctrl + D
- exit
- logout