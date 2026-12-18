# voice-dubbing-studio-voices

`voice-dubbing-studio` 技能的远程声优库：3 条主线音色 + 10 条扩展音型（含阴邪男人 A/B 备选），共 15 条 wav。技能首次调用时按 `voices/manifest.json` 自动下载并校验 sha256。

## 目录

```
voices/
  index.json            # 音色元数据（13 条：3 主线 + 10 音型）
  manifest.json         # 下载清单（路径 / 字节数 / sha256）
  zh-CN/                # 主线精修参考音（包络 0.95–0.99）
    0012_温柔女生_重录.wav
    0006_温柔男生_重录.wav
    0034_主播男生_重录.wav
  archetypes/           # 扩展音型（生成参考音，已裁首尾静音）
    a01_狠辣大汉.wav  a02_温柔婆婆.wav  a03_慈祥爷爷.wav  a04_幼稚少女.wav
    a05_温婉妇女.wav  a06_正义男人.wav  a07_幼稚男孩.wav  a08_温婉男人.wav
    a09_恶毒女人.wav  a10_阴邪男人.wav（C 版，默认）
    a10x_阴邪男人A.wav  a10x_阴邪男人B.wav（备选）
```

## 怎么用

技能内：

```powershell
# 首次使用：按 manifest 拉全部音色到本地 assets/voices
& py -3 scripts\fetch_voices.py --pull

# 只体检，不下载
& py -3 scripts\fetch_voices.py --check
```

国内直连 `raw.githubusercontent.com` 常被墙，脚本内置镜像前缀，可用 `--mirror` 指定：

```
https://gh-proxy.com/https://raw.githubusercontent.com/jiakxiao/voice-dubbing-studio-voices/main/voices/
```

## 音色一览

| id | 名称 | 年龄性别 | 听感 |
| --- | --- | --- | --- |
| zh-0012 | 温柔女生 | 青年女 | 中正自然、中速偏慢 |
| zh-0006 | 温柔男生 | 青年男 | 柔和带戏剧起伏 |
| zh-0034 | 主播男生 | 中年男 | 暗色厚实、播音腔 |
| zh-a01 | 狠辣大汉 | 中年男 | 粗粝沙哑、压着说 |
| zh-a02 | 温柔婆婆 | 老年女 | 温软带沙 |
| zh-a03 | 慈祥爷爷 | 老年男 | 低沉温和 |
| zh-a04 | 幼稚少女 | 儿童女 | 奶声清亮 |
| zh-a05 | 温婉妇女 | 中年女 | 柔润亲近 |
| zh-a06 | 正义男人 | 中年男 | 结实明亮 |
| zh-a07 | 幼稚男孩 | 儿童男 | 尖亮短促 |
| zh-a08 | 温婉男人 | 青年男 | 柔润清透、不女气 |
| zh-a09 | 恶毒女人 | 中年女 | 尖细带笑，笑意不到眼底 |
| zh-a10 | 阴邪男人 | 中年男 | 阴柔气声、字间停顿、句尾近耳语 |

## 许可（重要）

**只允许个人非商业使用，不允许修改，不允许商用。**
商用必须取得作者书面授权，或按作者逐案确认的署名方式使用；公开使用一律须保留本仓库链接与作者 `jiakxiao`。
完整条款见 [LICENSE](./LICENSE)。
