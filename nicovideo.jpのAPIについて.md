# 概要
ニコニコ動画のAPI周りの覚書

## 認証関連
### ログイン
#### Request
~~~~typescript
{
    method: "POST",
    uri: "https://account.nicovideo.jp/api/v1/login",
    form: {
        mail_tel: email,
        password: password,
    },
}
~~~~

URLは<https://secure.nicovideo.jp/secure/login>でも良さそう(古い？ので非推奨の可能性あり)

#### Response
ログイン成功時に`user_session`がCookieにセットされる。

## 動画

### WatchAPI
#### Request
~~~~typescript
{
    method: "GET",
    uri: "http://www.nicovideo.jp/watch/" + videoId,
}
~~~~
validな`user_session`がCookieに含まれている必要あり。

#### Response

成功時でも色々。
UserAgentやCookieの値によってレスポンスは変化する。
1. Flash PlayerのデフォルトUA: 古のHTML4.01のページ(詳しくは見ていない)
2. モダンなブラウザのデフォルト: Flash Playerのページ。`#watchAPIDataContainer`のコンテンツが最重要データ。
3. モダンなブラウザで`isHTML5=1`をCookieに含める: HTML5プレイヤーのページ。`#js-initial-watch-data`の`data-api-data`属性値に最重要データ。

### コメント取得 (JSON)

#### Request
~~~~typescript
{
    method: "POST",
    uri: "http://nmsg.nicovideo.jp/api.json/",
    body: CommentRequestParameters,
}
~~~~