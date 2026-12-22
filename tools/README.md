# Subaru Tap 开发工具

本目录不参与网页运行。下列命令都在仓库根目录、用 Node.js 执行，无须安装 npm 依赖。

## 检查当前版本

```sh
node tools/verify_runtime_mapping.mjs
node tools/verify_interaction_queue.mjs
node tools/verify_toy_cloud_flow.mjs
```

- **音阶与内嵌音频**：当前只有 `voice_a`、`voice_b`、`voice_c` 三段采样，每段对应 D5、C5、A4、G4 四档。检查会核对主脚本中的映射、WAV 文件及内嵌采样。
- **输入**：按下或点按触发一次，声音按八分音符对齐；横滑、竖滑和长按不会自动连续触发。检查针对这些约定，不是一次真实浏览器试听。
- **页面流程**：核对开始按钮、形象资源、节奏与 BGM 等页面和脚本约定。要核对实际听感及手感，按[项目首页](../README.md)的本地试玩说明打开浏览器，用键盘和触屏各试一遍。

## 修改当前音频后

`tools/build_audio_data.mjs` 只读取 `audio/voice_a.wav`、`audio/voice_b.wav`、`audio/voice_c.wav`，生成网页需要的 `audio-data.js`。构建会覆盖此文件；只想验证时，运行上面的三个检查即可。

```sh
node tools/build_audio_data.mjs
node tools/verify_runtime_mapping.mjs
```

## 旧素材工具

`analyze_pitch.py`、`find_piano_minimax.py` 面向早期的其他音色与钢琴模式；`build_character_animation.mjs` 用于旧角色序列帧。这些脚本保留作参考，不是当前三段采样版本的构建步骤，也不应将旧音色或滑动规则当作本版验收标准。
