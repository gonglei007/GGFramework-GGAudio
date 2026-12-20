# GGAudio 发布记录

## v0.1.0-preview.2

首个独立 UPM 预览版。音频 API 和包版本沿用 [Core 的 Audio 10dcb4e](https://github.com/gonglei007/GGFramework-Core/tree/10dcb4e05dfaed3fdb683028c5400360c44bd49d/Optional~/Audio)。

- 声部按轮次复用，音乐可在暂停、焦点变化后续播。支持运行时创建的音频片段和 PCM16 WAV 编解码。
- 保留包 ID、命名空间、程序集名和原有 Unity GUID。仅依赖 Unity Audio 模块，可脱离 Core 主包安装。
- 升级时替换原依赖的 Git URL。回退时恢复原 URL 和锁文件。请勿并存两份源码。
- 共享 Unity Regression 在 Windows 上用临时项目执行 15 项 Play Mode 测试。历史移动端记录的范围见 [README](README.md)。
