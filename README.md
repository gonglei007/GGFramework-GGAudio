# GGFramework · GGAudio

[![Unity Regression](https://github.com/gonglei007/GGFramework-GGAudio/actions/workflows/unity-regression.yml/badge.svg?branch=main)](https://github.com/gonglei007/GGFramework-GGAudio/actions/workflows/unity-regression.yml) [![UPM](https://img.shields.io/badge/UPM-0.1.0--preview.2-orange)](https://github.com/gonglei007/GGFramework-GGAudio/releases/tag/v0.1.0-preview.2)

为每个宿主管理独立的音效声部、背景音乐和临时音频。适用于 Unity 2021.3 及以上，仅依赖 Unity Audio 模块。音频素材的加载和缓存由调用方负责。

[框架文档](https://github.com/gonglei007/GGFramework-Docs) · [Demo 体验](https://github.com/gonglei007/GGFramework-Demo) · [Core](https://github.com/gonglei007/GGFramework-Core) · [发布说明](CHANGELOG.md)

## 安装与迁移

在 Unity Package Manager 中选择 **Install package from Git URL**，输入下方依赖值。也可以将这一项合入项目 `Packages/manifest.json` 的 `dependencies`。

```json
"com.gonglei.ggframework.core.audio": "https://github.com/gonglei007/GGFramework-GGAudio.git#v0.1.0-preview.2"
```

如果原来使用 Core 的 `?path=/Optional~/Audio`，只需替换同一项的 URL，待 Unity 解析后提交 `packages-lock.json`。保留 `GGFramework.Core.Audio` 命名空间、运行时和测试程序集及原有 GUID。不要同时拷入旧源码。离线安装可直接选择本仓库根目录的 `package.json`。

## 快速开始

把下面的脚本挂到带有播放生命周期的 GameObject，指定音乐和点击音效。场景需要启用 AudioListener。调用 `PlayClick()` 试听，切换焦点时音乐会暂停或恢复。

## Play caller-owned clips

```csharp
using GGFramework.Core.Audio;
using UnityEngine;

public sealed class GameAudio : MonoBehaviour
{
    [SerializeField] private AudioClip music;
    [SerializeField] private AudioClip click;
    private AudioChannels channels;

    private void Awake()
    {
        channels = new AudioChannels(gameObject, effectVoiceCount: 12);
        channels.ReplaceMusicClip(music);
        channels.SetFocused(Application.isFocused);
        channels.SetEnabled(effectsOn: true, musicOn: true);
    }

    public void PlayClick() => channels.PlayEffect(click, 0.7f);
    private void OnApplicationFocus(bool focused) => channels?.SetFocused(focused);
    private void OnApplicationPause(bool paused) => channels?.SetApplicationPaused(paused);
    private void OnDestroy() => channels?.Dispose();
}
```

Use the APIs on the Unity main thread. An instance owns a fixed pool of round-robin effect sources, one looping music source and a lazily created auxiliary source. Turning effects off, losing focus or pausing the app stops effect and auxiliary playback. Music resumes from its paused position once music is enabled, the app is focused and the app is unpaused. After replacing music on an already active channel, call `SyncMusic()` to start the new clip. The caller retains ownership of all clips handed to `AudioChannels`.

## Play transient audio

- `OwnedClipPlayback` takes ownership of runtime-created clips accepted by `Play` during Play Mode. Replaying the same clip keeps it. Switching clips, calling `Release()` or disposing destroys the previous owned clip using Unity's deferred destruction. `Stop()` keeps the clip available for replay. Pass shared, imported or cached clips to `AudioChannels`.
- `Pcm16Wave` encodes and decodes little-endian 16-bit PCM WAVE. The count and limit are in interleaved samples across all channels. Encode requires whole frames. The default decoder accepts up to two channels, 8–96 kHz and 1,572,864 samples. A rejected input returns `false` and clears the outputs.

## Run tests

Install Unity Test Framework, add `com.gonglei.ggframework.core.audio` to the project's `Packages/manifest.json` top-level `testables` array and run the **Play Mode** tests from `GGFramework.Core.Audio.Tests`. The suite covers AudioSource playback, focus and pause, ownership and disposal, and WAV round trips and validation. Enable audio in the test project.

All 15 Play Mode tests passed on Windows in Unity 2021.3.45f1 and Unity 6000.3.13f1.

The November 2026 [Windows](Documentation~/AudioValidation-20261120.md), [Android](Documentation~/AudioAndroidValidation-20261120.md) and [release-configuration](Documentation~/AudioReleaseValidation-20261120.md) records describe earlier game integration builds.

## 自动化 Unity 回归与 CI

[本仓契约](ci/unity-regression.json)在包外生成空项目，加载根包并运行 Play Mode 测试。使用 Unity `6000.7.0f1`，启用音频。检查播放和声部复用、焦点切换、暂停续播、销毁归属和 WAV 边界。

- 从已审查的 Demo 仓库根目录，按[一次性 Windows runner 使用说明](https://github.com/gonglei007/GGFramework-Demo/blob/main/tools/ci/README.md#ci-触发与-runner-启动)运行 [Start-OneShotRunner.ps1](https://github.com/gonglei007/GGFramework-Demo/blob/main/tools/ci/Start-OneShotRunner.ps1)。指定 `-Repository gonglei007/GGFramework-GGAudio` 和本仓的完整提交 SHA。
- 作业固定使用 [Demo 执行器 `4fcb686`](https://github.com/gonglei007/GGFramework-Demo/tree/4fcb6865db452940849c800cedc7117db48ed819/tools/ci)。核对实际 Unity 作业与上传的 `results.json`。
