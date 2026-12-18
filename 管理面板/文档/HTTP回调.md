# HTTP 回调（interactions）

只在 `接入方式: http` 时有意义；交互令牌就是交互体里的 `token`，deferred 之后 15 分钟内有效。

HTTP 回调已实现全类型：`PING` 立刻回 `{"type":1}`；斜杠命令（`type 2`）回 `type 5` deferred、按钮下拉（`type 3`）回 `type 6`、模态提交（`type 5`）回 `type 5`，三者都由 `异步` 后台任务跑用户词库，再用交互令牌 `PATCH /webhooks/{APPID}/{token}/messages/@original` 补结果；自动补全（`type 4`）不能 defer，同步跑词库并把返回值当 `choices` 数组回 `type 8`。

自动补全（`type: 4`）里词库的返回值必须是选项数组，直接作为 `type: 8` 的 `choices` 回给 Discord：

```n
返回 [{"name":"显示文本","value":"回填值"}]
```

斜杠命令清单放 `<库目录>/资源/命令.json`（数组=全局，或 `{"guild":"…","commands":[…]}`），`http` 方式启动/重载时自动 `PUT` 注册；配置项 `命令服务器` 可把它改成服务器命令（即时生效）。
