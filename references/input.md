# 固定脚本输入与运行契约（`scripts/render.py`）

随包唯一固定脚本 `scripts/render.py`（100% 离线，仅依赖端内沙箱预装的 Python 3.10+ 标准库、`Pillow` 与 `NumPy`，零外链、零额外依赖安装）承担两项确定性职责：
1. **阶段前 `prepare`**：把本次需要的随包参考图（`assets/style-*.jpg` 与 `assets/layout-*.jpg`）导出到沙箱输出目录，并返回 `status: "needs_background"`（退出码 `2`），供端内 Agent 私下读取并转为真实媒体附件传入 Seedream 5.5；
2. **阶段二默认渲染 `render`**：将 Seedream 5.5 产出的干净风格化排字海报，确定性地加工为透亮发光柔焦颗粒海报。

## 1. 唯一固定命令

工作目录固定为当前工作区（`.`），所有路径必须为相对工作区的真实路径（禁止绝对路径、`..`、素材代号或 URL）：

```text
python3 '<包路径>/scripts/render.py' --out '<独立输出目录>' --config-json '<JSON配置对象>'
```

- Bash 外层用单引号包裹路径与 JSON；JSON 字符串统一使用双引号；若 JSON 内出现英文单引号 `'`，在 Bash 单引号层写作 `'\''`。
- 输出目录必须独立于技能包和工作区根目录本身；每张海报的渲染必须使用独立子目录（如 `out/item-01`、`out/item-02`），参考图准备可使用 `out/refs`。

## 2. `--config-json` 字段说明

### 模式 A：准备参考图（`action: "prepare"`，调 Seedream 5.5 前必跑）

| 字段 | 必填 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `action` | 是 | `string` | — | 固定填 `"prepare"` |
| `presets` | 否 | `string[]` | 全部 4 套 | 本批任务用到的预设数组，如 `["rose","night"]` |
| `preset` | 否 | `string` | — | 单图任务简写，如 `"night"`（与 `presets` 二选一） |

示例：
```json
{"action":"prepare","presets":["rose","night","mist","frost"]}
```

### 模式 B：后处理渲染（默认 / `action: "render"`，收回 Seedream 成图后必跑）

| 字段 | 必填 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `action` | 否 | `string` | `"render"` | 可省略，或填 `"render"` |
| `image` | 是 | `string` | — | 第一阶段 Seedream 5.5 生成并投放到工作区的相对路径（PNG / JPG / WEBP） |
| `preset` | 否 | `string` | `"mist"` | 预设名称，与第一阶段一致：`"mist"`、`"rose"`、`"night"`、`"frost"` |
| `index` | 否 | `int` | `1` | 原图顺序号（从 1 开始的正整数），用于批量结果核对 |
| `glow` | 否 | `string` | `"normal"` | 光学 Pro-Mist 柔光强度：`"light"` / `"normal"` / `"strong"` |
| `grain` | 否 | `string` | `"normal"` | 多尺度银盐胶片颗粒粗细：`"fine"` / `"normal"` / `"coarse"` |
| `softness` | 否 | `string` | `"normal"` | 笔画保护柔和微雾强度：`"light"` / `"normal"` / `"strong"` |
| `seed` | 否 | `int` | 自动确定性哈希 | 可选非负整数随机种子，省略时按预设与文件名自动确定性计算 |

## 3. 光学处理管线说明（全自动，零裁切、零变形）

1. **笔画保护透亮提亮与通透空气薄雾（Luminous Air Grade）**：不压暗高光白点，通过中亮部通透伽马提亮与按预设调谐的 Screen 空气感暗部薄雾（例如 `night` 预设在深色皮革与暗部叠入通透蓝调光雾，`rose`/`mist`/`frost` 分别叠入粉雾/青雾/冰蓝薄雾），同时严格保护细字笔画反差不被洗灰。
2. **笔画保护微雾与珍珠白 Pro-Mist + Orton 自发光柔光**：
   - 自动检测高反差纤细文字笔画（含亮度与色度反差），保护文字核心锐度；
   - 以清透珍珠白色温（不发黄、不发灰）和更敏锐的中高光门控提取脸部受光面、发丝/毛领逆光、星点与暗底亮字，叠加内/中/广三半径柔和光晕与轻柔 Orton 通透自发光光泽，通过光学 Screen 混合呈现出通透明亮的胶片散光质感。
3. **尺度不变三层银盐胶片颗粒**：按固定 35mm 虚拟乳剂尺度合成细晶粒 + 中有机团簇 + 极淡棉纸肌理（95% 纯亮度单色颗粒，杜绝数码彩色杂点），按胶片 D-log-E 密度曲线分布并对纤细字形做适度保护，确保 1K/2K/4K 与多张批量成品颗粒质感完全一致。

## 4. `stdout` 单 JSON 状态与错误码

- **`status: "needs_background"`（退出码 `2`，`prepare` 模式正常返回）**：
  - `background.unique_reference_files`：已导出到工作区的去重参考图相对路径数组，供端内 Agent 私下读取载入为真实媒体附件（**严禁发布给用户**）；
  - `background.preset_bindings`：每个预设对应的 `style_ref`（图 2）与 `layout_ref`（图 3）路径映射；
  - `checks.external_network_urls: 0`。
- **`status: "success"`（退出码 `0`，渲染模式成功）**：
  - `artifact.relative_path`：最终高清 PNG 路径（`<out>/poster.png`），**唯一允许正式发布的文件**；
  - `qa.compare_relative_path`：前后对比与 1:1 局部细节质检图（`<out>/work/qa_compare.jpg`），**仅供私下质检，严禁发布**；
  - `checks`：包含 `glyph_coverage: "ok"`、`external_network_urls: 0`、`optical_glow_applied: true`、`silver_grain_applied: true`。
- **`status: "failed"`（退出码 `1`）**：
  - 返回 `error.code`（`path`、`output`、`input`、`size`、`decode`、`config`、`preset`、`glow`、`grain`、`softness`、`seed`、`index`、`exists`、`reference_missing`、`arguments`、`render_error`）、`error.message` 与 `error.remedy`；
  - 仅按明确原因修正路径或 JSON 参数并更换全新输出目录重跑最多 1 次，不得重跑 Seedream 生图。
