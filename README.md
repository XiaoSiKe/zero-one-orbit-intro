<h1 align="center">⚙️ 零一·环轨启序</h1>

<p align="center">
  <strong>零一玩家｜01PLAYER · DSH 黑白机械环轨开场动效</strong>
</p>

<p align="center">
  让每一次启动，都成为从想法走向实践的起点。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.1.2--rixin.3-242424?style=flat-square" alt="已发布版本 1.1.2-rixin.3">
  <img src="https://img.shields.io/badge/Node.js-20%2B-242424?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js 20+">
  <img src="https://img.shields.io/badge/DSH-%E9%A2%84%E8%A7%88%E7%89%88-242424?style=flat-square" alt="DSH 预览版">
</p>

<p align="center">
  <a href="#purpose">🎯 项目主旨</a> ·
  <a href="#preview">🖼️ 动效一览</a> ·
  <a href="#getting-started">🚀 本地预览</a> ·
  <a href="https://github.com/XiaoSiKe/zero-one-orbit-intro/releases">📦 下载 Release</a>
</p>

<p align="center">
  <img src="materials/previews/rixin-opening.png" alt="零一·环轨启序：零一玩家品牌开场" width="960">
</p>

---

<a id="purpose"></a>

## 🎯 项目主旨

「环轨启序」是零一玩家制作的 DeepSeek Harness（DSH）开场动效。银灰徽记亮起后，画面依次呈现访问确认、双环归位和机械锁定，最后进入欢迎幕。

## 这里是「零一玩家｜01PLAYER」！

> **一个以大学生为主要群体、面向全社会开放的「AI 共创社区」！**
> **我们把现实生活看作一个开放的世界游戏：「地球Online：零一玩家」，每个人都是自己故事的主角！**
> **我们带着「玩家」的勇气与好奇心，在实践中不断探索与成长，完成自己的从零到一！**

<a id="preview"></a>

## 🖼️ 动效一览

| 🪪 玩家身份 | ⚙️ 机械节奏 | 🔊 本地声音 |
| :--- | :--- | :--- |
| 原始银灰 Logo、社区名称与欢迎幕，呈现零一玩家共同的身份。 | 近纯黑底板、双环反向归位、导轨锁定与干净淡出。 | 机械音效与语音素材在本地播放，首次交互后解锁声音。 |

<table>
  <tr>
    <th align="center">🔓 访问确认</th>
    <th align="center">🛰️ 环轨核验</th>
  </tr>
  <tr>
    <td width="50%"><img src="materials/previews/rixin-authorization.png" alt="零一·环轨启序：访问确认" width="100%"></td>
    <td width="50%"><img src="materials/previews/rixin-verification.png" alt="零一·环轨启序：机械环轨核验" width="100%"></td>
  </tr>
</table>

<p align="center"><sub>以上均为当前机械环轨版的实际浏览器截图。完整动效请打开本地预览。</sub></p>

<a id="getting-started"></a>

## 🚀 本地预览

需要 **Node.js 20 或更新版本**。无运行时依赖，无需执行 `npm install`。

```sh
git clone https://github.com/XiaoSiKe/zero-one-orbit-intro.git
cd zero-one-orbit-intro
npm start
```

打开 **[本地预览 →](http://127.0.0.1:4178/preview/rixin.html)**。macOS 也可以双击仓库根目录的 `打开DSH2预览.command`。

| 🎮 操作 | 💡 说明 |
| :--- | :--- |
| 开始播放 | 打开页面后自动开场。 |
| 继续推进 | 前两步点击「授予访问权限」「确认身份」，或按 Enter / 空格。 |
| 跳过开场 | 点击右上角 SKIP，或按 Esc。 |
| 再看一遍 | 动效结束后点击「重新播放」。 |

声音在首次点击或按键后解锁。画面里的授权和身份确认仅用于动效交互。

## 📦 下载与版本

仓库源码与 `dist/` 内的构建包为 `1.1.2-rixin.4`，接入目标是 DSH `0.2.2-rc.1`。

前往 **[GitHub Releases →](https://github.com/XiaoSiKe/zero-one-orbit-intro/releases)** 下载预览版。

| 📁 下载文件 | 📝 用途 |
| :--- | :--- |
| `dsh-startup-screen-rixin-1.1.2.tgz` | DSH 插件包，包内版本为 `1.1.2-rixin.3`。 |
| `Source code (zip)` / `Source code (tar.gz)` | 完整源码、截图与本地预览入口。 |
| `SHA256SUMS.txt` | 插件包的 SHA-256 校验值。 |

> **🧪 当前适配状态**
>
> 已发布的 `1.1.2-rixin.3` 完成了独立浏览器预览和自动化回归。面向 DSH `0.2.2-rc.1` 的源码迭代已打包，桌面实机验收待完成。安装说明与适配状态见 [工程文档](dsh-startup-screen/RIXIN.md)。

## 🛠️ 维护入口

```sh
npm test                # 自动化回归检查
npm run sync:styles     # 编辑品牌 CSS 后同步运行时样式
npm run build:plugin    # 生成 dist/ 下的插件包
```

| 🗂️ 位置 | 📝 内容 |
| :--- | :--- |
| [dsh-startup-screen/](dsh-startup-screen/RIXIN.md) | 源码与工程说明。 |
| `dsh-startup-screen/rixin-brand.css` | 品牌样式真源。 |
| [materials/previews/](materials/previews/README.md) | 当前截图与机械音效试听。 |

构建只生成插件包，不会安装、启用或重启 DSH。

## 📚 来源与许可

基于 [沈宏宏的 dsh-startup-screen](https://github.com/6shenhonghong9/dsh-startup-screen) 1.1.2 二次开发，保留上游 Git 历史与 [MIT 许可](dsh-startup-screen/LICENSE)。零一玩家完成品牌与机械环轨动效定制。

第三方人声与音效沿用上游素材，权利说明见 [上游原始说明](dsh-startup-screen/UPSTREAM.md#免责声明) 与 [音频字段文档](dsh-startup-screen/AUDIO-FIELDS.md)。代码许可不覆盖第三方素材及社区品牌标识。

---

<p align="center">
  <strong>零一玩家｜01PLAYER</strong><br>
  <sub>AI 共创社区</sub>
</p>
