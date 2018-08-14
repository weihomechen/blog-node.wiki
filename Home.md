Welcome to the blog-node wiki!

使用前请先阅读[readMe](https://github.com/weihomechen/blog-node/blob/master/README.md)

## 上传（图片等）报错

请使用正确的配置信息：

```js
// config.default.js
exports.oss = {
  // use the correct config、accessKeyId、accessKeySecret
  client: {
    accessKeyId: your accessKeyId,
    accessKeySecret: your accessKeySecret,
    bucket: your bucket,
    endpoint: your endpoint,
    timeout: '60s',
    secure: true,
  },
};
```



