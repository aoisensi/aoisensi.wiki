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
### /api/oauth/login
``` json
{email: "aoisensi@example.com", password: "ezpswd"}
```
### /api/oauth/refresh
#### Headers  
```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzUxMiJ9.eyJpc3MiOiJFbGxvLCBQQkMiLCJpYXQiOjE0NjQ3NDc3ODMsImp0aSI6IjFmMjQ2NmNhOGE3YzcwOGQ1Njk5YmYyZTI4MTIzMGIzIiwiZXhwIjoxNDY1MzUyNTgzfQ.nni5AlGN0AN17ea-0H6-tsBNMfHzUvsIHWH4_KOjWZhAjvlxPftkORfaS3Ejkd6x8lLITTWHDbGEZ0CGGnQLU-E9WjR_EO3TkXvD8efnnS9Qt1EwMrAyludgh0xKPUCYaFKRL2UaZf3aNOKBjd6cHl0jAwUE_IZ4L0OlzMEpvbznd7IFmInSL5pjCGi-mQXh4tCklyeALmlLZuCPbXOGsdpLTZLxKigCDn2qOX7lGEtpTA0rC-bFGFU8PQmtvCB8DFrSeHkRMeFg0sUpwSlwovv9sQ4KeoK6L3XMPWMjQ91yZEel1WMU8oyzEbz_-DMCdLXOAIONLCHqk7njHLHbbw
```
rfc7523
