 エンドポイント
`https://ello.co/api/v2/`

## streams/noise
- per_page
Starredを取得？

## notifications
- per_page
通知を取得？

## profile
自分のプロフィールを取得？

## discover/posts/recommended
- per_page
おすすめ投稿を取得？

## friend
- per_page
タイムラインを取得？

## users
- per_page
- terms 検索する場合の検索文字列
ユーザーを取得？

### users/~{username}
指定ユーザーを取得？

### users/~{username}/loves
指定ユーザーの♡一覧を取得？

### users/~{username}/following
指定ユーザーのフォロー一覧を取得？

### users/~{username}/posts
指定ユーザーの投稿一覧を取得？

### users/~{username}/followers
指定ユーザーのフォロワー一覧を取得？

## posts
- per_page
- terms 検索する場合の検索文字列
指定投稿を取得？

###POST method
投稿
- content-type:application/json
``` json
{"body":[{"kind":"text","data":"hello ello"}]}
```


## OAuth2
`/api/oauth/login`
`/api/oauth/refresh`
### grant_type
- password
- client_credentials
- authorization_code
- refresh_token
- urn jwt

rfc7523