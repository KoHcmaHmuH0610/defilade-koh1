# koh1 · Defilade 断肢模组（EA 正式版 / Demo）

> ⚠ 适配 **Defilade EA（正式）版 v0.1.238**（Steam appid 5246700 / buildid 27412137），并兼容 **Defilade Demo v0.1.212**（appid 5592220）。
> 发布标注：**EA（正式）版 · 游戏版本 v0.1.238**。

koh1 是给 Defilade 做的断肢模组。v3.0.0 起两条产品线共用一个包，安装器自动识别（EA → avrt 直扫；Demo → project.binary）。每个版本两种形态，**按环境二选一，不要同时装**：

| 形态 | 给谁用 | 说明 |
|---|---|---|
| **独立版** | 纯净游戏（EA 正式版 / Demo 均可） | EA：`avrt.dll` + `mods\koh1` + `mods\koh_shared`（不改 pck / exe）；Demo：`project.binary` + `DefiladeKoh1v1`；安装器自动识别 |
| **组件版（香草）** | 香草官方版 v2.89（香草官方 v2.x）整合环境 | `mods/` 组件形态。包内 `香草官方版/mods/` 就是香草要复制的文件（`koh1` + `koh_shared`） |

## 下载

去 [Releases](../../releases) 选版本，每个 Release 附「独立版 + 组件版（香草）」两个 zip：

- **v3.0.0（最新）— EA（正式）版 v0.1.238** — 首次支持 EA 正式版：安装器自动识别 EA / Demo；EA 走 avrt 路线（不碰 exe / pck / project.binary）；实测全功能自检 19/19、扩充代价 8/8、禁手 15/15、战斗 / 塞子 / 存活断肢 / 渲染全通过，SCRIPT ERROR 0。功能同 v2.6.0：六部位断肢、活着断肢、真实档扩充持续代价、自动降档、双臂禁手、原版风格 F9 面板。
- **v2.6.0（Demo）** — 真实档扩充持续代价（单臂换弹 ×1.5、瞄准抖动 ±30% 且稳枪更慢、断腿爬行更频繁 / 倒地延迟 3 秒爬起、断肢痛叫音效 + 1.6 秒踉跄）；面板改为原版 HudLook/Dossier 风格（F9 开关、layer 121、拖动位置存 user://koh1_ui_layout.cfg、视角按钮走原生 UnitCam）；自检 18/18、禁手 15/15。
- **v2.5.0** — 双臂缺失的士兵禁止一切用双手的行为；禁手自检 15/15、全功能回归 18/18。
- **v1.13.0（一代）** — 1.x 系列版本，新增 `koh_shared` 共享层。

> 附件文件名用 ASCII（GitHub 上传会吞中文）：`standalone` = **独立版（EA 正式版 / Demo）**，`component-vanilla` = **组件版（香草）**；附件 Label 也标了中文。

## 备注

- **EA（正式）版 v0.1.238** 用独立版：安装器自动识别目录（`Defilade` / appid 5246700）并走 avrt 路线。
- **Demo v0.1.212** 用独立版（旧 project.binary 路线，兼容保留）；组件版给香草整合环境使用。
- EA 适配的 koh1 版本号：**v3.0.0**（按产品换代 v2.6.0 → v3.0.0）。
- 详细迁移说明见包内 `MIGRATION.md`。
