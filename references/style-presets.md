# 预设配色、固定直链与三图解耦规范

本技能将**“柔焦喷绘画风参考（图 2）”**与**“高张力字版排版参考（图 3）”**彻底解耦并内置于 `assets/`，支持直接绑定包内文件、经 `scripts/render.py`（`action: "prepare"`）导出到沙箱私下读图转为真实媒体附件，或使用下方锁定 Commit 的公开直链导入为端内素材 ID，确保每次调用 Seedream 5.5 均真实传入 3 张图片，杜绝单图脑补漂移。

## 1. 四套预设、三图绑定与精确默认版式对照表

| `preset` | 图 2：纯无字风格参考（禁止抄入的物体） | 图 3：纯空心字版参考（中心无物体） | 适用题材 | 精确背景渐变、主标题排版与默认英文文案（用户未改文案时严禁擅自改动或加中文） |
| :--- | :--- | :--- | :--- | :--- |
| `rose` | [style-rose.jpg](../assets/style-rose.jpg)（山茶花束与蝴蝶结） | [layout-rose.jpg](../assets/layout-rose.jpg) | 宠物、花束、甜品、礼物、暖调静物 | 顶部奶白混浅灰粉→中央玫瑰粉光晕→底部柔和莓粉；**上方巨幅酒红拱弧花体 `Sweet`、下方对应巨幅酒红回环花体 `Heart` 上下环抱主体**（绝不挤在顶部单行）；左上 `A little warmth, / a gentle smile, / a stolen hour.`、右上 `A fleeting moment, / a secret shared, / a memory in bloom.`、左下 `With love, always.` + `All that I love / is here, in this / soft rosy light.`、右下 `For you, forever.` + `In a photograph, / a little of the glow / of a day gone by.`；两侧对称深酒红四角与八角星芒（非五角星）。 |
| `night` | [style-dusk.jpg](../assets/style-dusk.jpg)（雪屋与覆雪松树） | [layout-night.jpg](../assets/layout-night.jpg) | 近景/半身人像、演唱会、夜景、室内暖光人像 | 午夜靛蓝→柔钴蓝与蓝紫暗部层次 + 发际薄边浅蜜金逆光；顶部居中极细奶白小字 `The light lingers.`；**下半幅跨肩胸铺开上下错落两行奶白超大回环花体 `Blue`（上）与 `Hour`（下）**（绝不压成单行，绝不加中文副标题）；底部居中两行极细奶白诗句 `One song more and the whole city falls quiet. / I carry a little of the night back home.`；画面四角与主体边缘散落奶白四角星芒与极细星点。 |
| `mist` | [style-mist.jpg](../assets/style-mist.jpg)（红苹果） | [layout-mist.jpg](../assets/layout-mist.jpg) | 日光户外全身人像、街角咖啡馆、植物、日系静物 | 顶部雾霾青蓝极缓过渡至底部奶油浅黄 + 午后温暖逆光；左上小字 `A day in the light.`；**顶部九成画宽上下错位两行朱红超长卷笔花体 `Dear`（上）与 `Muse`（下）**；右中偏上小字 `Stay a little.`；底部居中两行朱红小花体 `A Quiet / Daydream` 及底边居中宽幅三行英文诗句；四周错落朱红多角星芒与淡白小星点。 |
| `frost` | [style-dusk.jpg](../assets/style-dusk.jpg)（雪屋与覆雪松树） | [layout-frost.jpg](../assets/layout-frost.jpg) | 自行车/交通工具、冬日雪景、运动、蓝调风景或潮玩物件 | 顶部深柔钴蓝→中段清透冰蓝→四周柔和蓝雾框；顶部居中三行极细白色小字 `Under a velvet sky, / one last glimmer of light / before the world turns blue.`；**中上方居中上下两行冰蓝半透明空心圆头霓虹发光字 `DREAM`（上大行）与 `IN BLUE`（下小行）**（绝不排成顶部单行，绝不自造副标题）；三枚白色蒲公英多射线星芒；底边居中三行极细白色英文诗句 `I wish I could keep a little of this blue...`。 |

## 2. 端内无法直接挂载包内/沙箱附件时的固定直链导入兜底表

仅当端内生图工具不支持直接传入包内 `assets/` 或 `prepare` 沙箱读出的图片附件、需要先通过 URL 导入为平台素材 ID 时使用（以下直链均锁定本仓库固定 Commit `87cce44027c4c503c72faec521577cdf5b8bc62c`，与随包 `assets/` 文件字节完全一致）：

- `style-rose.jpg`（`rose` 图 2）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/style-rose.jpg`
- `style-mist.jpg`（`mist` 图 2）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/style-mist.jpg`
- `style-dusk.jpg`（`night` / `frost` 图 2）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/style-dusk.jpg`
- `layout-rose.jpg`（`rose` 图 3）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/layout-rose.jpg`
- `layout-night.jpg`（`night` 图 3）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/layout-night.jpg`
- `layout-mist.jpg`（`mist` 图 3）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/layout-mist.jpg`
- `layout-frost.jpg`（`frost` 图 3）：`https://raw.githubusercontent.com/guangyuniu8023-arch/misty-glow-poster/87cce44027c4c503c72faec521577cdf5b8bc62c/assets/layout-frost.jpg`

## 3. 按题材构图与防漂移纪律

- **宠物 / 花束 / 独立静物（`rose` / `mist`）**：彻底移除原图室内地板、家具、沙发、桌面与人物腿部/衣物；主体居中占画高约 48%–55%，上下留足空间给 `Sweet` 与 `Heart` 巨幅花体环抱，头部半失焦、毛发归纳成蓬松软色团、眼神亮晶晶，边缘轻泛暖蜜柔光并融入粉雾。
- **近景 / 半身人像（`night`）**：脸部半失焦、以柔和色块保留五官间距与眼神神态，头发与衣角向深靛蓝背景化开；头顶在画高约 22%–27%，深色肩胸与外套自然延伸至画幅底边（绝不缩小悬浮）；清除屏幕文字与二维码，保留朦胧深靛蓝夜景/看台与零星暖色灯海层次，`Blue / Hour` 两行超大奶白花体跨过下半幅衣料、绝不遮脸。
- **户外 / 全身场景人像（`mist`）**：帽顶或头顶位于画高 38% 以下不撞顶部 `Dear / Muse` 大字，保留完整站姿与双腿；左侧遮阳伞、建筑门面与右侧大片绿植必须左右满幅铺开至画面最左与最右边缘（绝不缩成居中椭圆），仅在顶部三分之一顺畅融化进雾青蓝渐变、底边自然化入奶油浅黄。
- **折叠车 / 机械器物 / 蓝调场景（`frost`）**：严格保持机械折叠姿态、车轮重叠关系、配件位置与原始车架颜色（例如黑金车架绝不能变成白色）；彻底移除室内墙面地板，车体居中偏下（画高 43%–84%），辐条与细部化为朦胧柔焦色团，边缘如老喷绘隔着雾气洇开。
