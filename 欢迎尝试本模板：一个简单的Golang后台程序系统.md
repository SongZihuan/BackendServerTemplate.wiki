# 欢迎使用[BackendServerTemplate](https://github.com/SongZihuan/BackendServerTemplate)作为您即将开发的程序模板

## 介绍

本程序内置多个模块：

1. 命令行参数读取（基于`flag`包，功能较为简单，支持`bool`、`string`、`uint`和`int`）。
2. 配置文件读取和反向输出（内置`json`和`yaml`读取器，可以自定义扩展）。
3. 内置日志系统，可分级（`debug`、`info`、`warn`、`error`、`panic`），可输出到`stdout`、`stderr`、文件、按日期分割的文件、和自定义。
4. 内置断点标记系统，一旦遇到标记则会立马输出提示（生产环境下看将其关闭，但不用马上删掉代码中的标记）。
5. 支持信号量程序退出机制，常用于`Linux`，`Windows`也能用（但下面所提的`ConsoleAPI`更适用）。
6. 支持`Win32API`的`ConsoleAPI`，读取`Console`关闭事件，实现退出机制（执行清理任务），仅能用于`Windows`。
7. 多任务系统（多协程运行）或单任务系统，整个任务系统框架具备优雅推出机制。
8. 服务注册、启动、关闭、重启、删除。主要用于`Windows`的服务管理，不过`Linux`也能使用。

## 协议
本项目以`MIT LICENSE`开源协议发布，欢迎大家使用。