所有 API 都通过 `https://api.tsinghua.io` 访问。所有数据都以 JSON 格式发送和接收。

    curl -u 2013011187 https://api.tsinghua.io/users/me/attended

```http
HTTP/1.1 200 OK
Content-Encoding: gzip
Content-Length: 156
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Mar 2016 06:20:20 GMT
Vary: Accept-Encoding
Vary: Authorization
X-Ratelimit-Limit: 900
X-Ratelimit-Remaining: 895
X-Ratelimit-Reset: 1459459185
```

## 错误

```http
HTTP/1.1 404 Not Found
Content-Length: 58

{"message":"Resource not found."}
```

## 授权

使用 HTTP 基本认证，其中用户名为校园账号或证件号。

    curl -u 2013011187 https://api.tsinghua.io/users/me
    curl -u lisihan13 https://api.tsinghua.io/users/me

## 多语言支持

客户端可以使用 `Accept-Language` Header 指定语言。

    curl -u 2013011187 -H "Accept-Language: en" https://api.tsinghua.io/users/me/attended

支持的语言包括：

- `zh-CN` 简体中文，默认
- `en` 英文

若指定英文，服务器会尽可能抓取英文信息，在英文版本不存在时 Fallback 至对应的中文版本。目前支持英文的信息有：

- 课程名
- 课程所在院系
- 课程介绍（部分课程）
