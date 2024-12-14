# debugger vite of vue3

### 参考

[调试 vite vue 项目](https://juejin.cn/book/7070324244772716556/section/7136841909946810404?enter_from=course_center&utm_source=course_center#heading-1)

### 方式

* 方式一：vscode 调试

  步骤：

  1. 创建 .vscode/launch.json 的调试配置文件，并配置 -> Chrome Launch, 

     `runtimeExecutable`为`canary`，指定`canary`需要下载[chrome canary 构建版](https://www.google.com/intl/zh-CN/chrome/canary/)

     `userDataDir`为`false`

     `url`指定为开发服务器的**url地址**

     `runtimeArgs`可以配置 `--auto-open-devtools-for-tabs`, 自动打开检查

  2. 开发服务器启动

  3. 打断点

  4. 运行调试
