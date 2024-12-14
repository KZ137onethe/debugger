# Node.js Vscode debugger

### 参考

[前端调试通关秘籍 - zxg_神说要有光](https://juejin.cn/book/7070324244772716556/section)

### 方式

> 参考于[第13节](https://juejin.cn/book/7070324244772716556/section/7071920354117025824?enter_from=course_center&utm_source=course_center)

* 方式一：[用 Chrome DevTools 调试 node 代码](https://juejin.cn/book/7070324244772716556/section/7071920354117025824?enter_from=course_center&utm_source=course_center#heading-0)

  具体看链接

* 方式二：[用 VSCode Debugger 调试 node 代码](https://juejin.cn/book/7070324244772716556/section/7071920354117025824?enter_from=course_center&utm_source=course_center#heading-1)

  步骤：

  1. 通过npm script启动调试服务，通常是 `node --inspect-brk=指定端口 指定文件`
  2. 在"**指定文件**"中打断点
  3. 创建 .vscode/launch.json 的调试配置文件 -> Node.js Attach -> 修改`port`为"**指定端口**"
  4. 运行调试

  具体看配置文件

* ✨方式三：自动调试服务，再用 VSCode Debugger 调试 node 代码

  步骤：

  1. 创建 .vscode/launch.json 的调试配置文件 -> Node.js Launch Program -> 修改`program`为文件夹下"**指定文件**"
  2. 在"**指定文件**"中打断点
  3. 运行调试

​	具体看配置文件

### 配置参数

> 参考于[第15节](https://juejin.cn/book/7070324244772716556/section/7136739303689830436?enter_from=course_center&utm_source=course_center)

<img src=".\.images\debugger-options.png" alt="配置参考" style="zoom:80%;" />