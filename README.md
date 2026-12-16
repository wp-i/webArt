# WebArt · The Weight of Light

用光线、纤维和材质做一页可以滚动浏览的网页。**001 是目前唯一通过验收的设计。** 如果想改文案、替换图片或研究转场，直接下载它的独立 Vite 工程即可。

[下载 001 源码包 · v0.1.0](https://raw.githubusercontent.com/wp-i/webArt/main/public/weight-of-light-source.zip) · [查看设计源文件](designs/001-weight-of-light/) · [查看验收清单](public/templates.json)

[![The Weight of Light 的首屏](public/collection/001.webp)](public/collection/001.webp)

## 运行 001

使用 Node.js 22.12 或更高版本。解压源码包，在包含 `package.json` 的目录中执行以下命令，打开终端给出的地址。

```sh
npm ci
npm run dev -- --host 127.0.0.1
```

运行 `npm run build` 可生成静态文件。使用图片和字体前请查看包内的 `THIRD_PARTY_NOTICES.md`。如果已克隆整个仓库，同一份源码包位于 `public/weight-of-light-source.zip`。

## 公开仓库的范围

仓库根目录是作品目录与制作工具。**公开仓库不能独立启动完整首页**，也没有可直接访问的线上作品集。根目录的 `npm run dev` 和 `npm run build` 都会先检查未公开的审核记录，检查 006 时会因缺少 `review-queue` 停止。单独运行 001 无需这些文件。

[展示清单](public/showcase.json)记录了预览稿、版本和校验值。下面五稿供比较，尚未进入正式验收清单。各自进度见[项目交接](HANDOFF.md)。

<details>
<summary>查看五份对照稿及各自的源码</summary>

| 首屏 | 作品 | 对照稿 |
| --- | --- | --- |
| [<img src="public/collection/006-small.webp" width="200" alt="House of Ivory 首屏">](public/collection/006.webp) | **House of Ivory**<br>织物与室内空间 | [下载 0.4.2 源码包](https://raw.githubusercontent.com/wp-i/webArt/main/public/house-of-ivory-source.zip) |
| [<img src="public/collection/007-small.webp" width="200" alt="Campovivo 首屏">](public/collection/007.webp) | **Campovivo**<br>海岸农场与餐桌 | [下载 0.2.0 源码包](https://raw.githubusercontent.com/wp-i/webArt/main/public/campovivo-source.zip) |
| [<img src="public/collection/008-small.webp" width="200" alt="Sill 首屏">](public/collection/008.webp) | **Sill**<br>建筑与自然光 | [下载 0.2.0 源码包](https://raw.githubusercontent.com/wp-i/webArt/main/public/sill-source.zip) |
| [<img src="public/collection/009-small.webp" width="200" alt="Near & Far 首屏">](public/collection/009.webp) | **Near & Far**<br>人像摄影与色彩 | [下载 0.3.2 源码包](https://raw.githubusercontent.com/wp-i/webArt/main/public/near-and-far-source.zip) |
| [<img src="public/collection/010-small.webp" width="200" alt="Pace 首屏">](public/collection/010.webp) | **Pace**<br>精密仪表与拆解动画 | [下载 0.3.0 源码包](https://raw.githubusercontent.com/wp-i/webArt/main/public/pace-source.zip) |

</details>

## 维护与验收

完整流程需要原工作区中与审核记录匹配的素材和文件。维护者可参考[生产流程](docs/PRODUCTION_PIPELINE.md)、[自动化边界](docs/production/AUTOMATION_IMPLEMENTATION.md)、[质量协议](docs/production/QUALITY_PROTOCOL.md)、[首页检查记录](docs/qa/2026-10-19-automation-homepage.md)和[下一步](docs/NEXT_STEPS.md)。在公开仓库根目录可用 `npm run workflow:status` 查看进度。
