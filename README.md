# dsh-live2d-pet

> A Live2D companion for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — state-driven expressions, mouse tracking, drag-to-place, mobile touch support, and a middle-click slipper that smacks the pet.
>
> DSH 桌宠 Live2D 插件：状态联动表情、鼠标跟随、拖拽摆位、移动端触摸拖拽，以及鼠标中键抄起拖鞋抽它。

![preview](docs/preview-deepseek.png)

## ⚠️ 重要：本仓库不附带 Live2D 模型

- 本仓库 **不含任何定制模型**：`.moc3`、贴图、`.exp3.json` 表情、`.motion3.json` 动作都没有打包进仓库。上面的预览图只展示效果，模型文件不随仓库分发。
- **用你自己的模型**：把模型目录放进 `assets/live2d/<你的目录>/`，再把配置里的 `model` 指向 `<你的目录>/xxx.model3.json`。
- **想先跑起来**：用仓库自带的官方 Haru 示例模型 `haru/haru_greeter_t03.model3.json`（© Live2D Inc.）；也可以切到 `feat/tororo`（白猫）/ `feat/hijiki`（黑猫）分支，直接使用分支下的示例模型。
- 模型版权归原权利方所有，公开分发前请自行确认授权。

## ✨ 1.x 定制版更新

### 一、移动端兼容

- **触摸拖拽**：手机上直接拖动桌宠，松手后位置会被记住
- **高 DPI 渲染**：按 `devicePixelRatio` 初始化画布，高分屏不再糊
- **自适应缩放**：画布尺寸与模型缩放不再按桌面写死，窄屏也不溢出

### 二、鼠标中键拖鞋击打 + 音效

- **鼠标中键**：抄起拖鞋（光标变拖鞋，表情切换成闭眼挨打态）
- **拖鞋模式下再按中键**：抽下去——击打动作 + 音效，脑袋随鼠标方向转动
- **右键 / Esc**：放下拖鞋，恢复正常待机
- 击打与点击音效已内嵌进构建产物，无需额外音频文件

## 安装

### A. npm（推荐 · 必须带精确版本 1.2.0）

> **为什么必须写版本号**：pnpm 11 默认启用 `minimumReleaseAge`（按分钟计），会把刚发布不久的版本当作「太新」过滤掉。按包名裸装会**静默装成旧版 0.1.2**，不报错。写成 `@1.2.0` 即可，pnpm 还会自动把它记进 profile 的 `minimumReleaseAgeExclude`。

```bash
# 在 DSH 里装（profile 换成你自己的）
dsh plugin --profile web add dsh-live2d-pet@1.2.0

# 直接用 pnpm（在 profile 目录里）
pnpm add dsh-live2d-pet@1.2.0
```

如果希望以后**按包名**也能自动拿到最新版，在 profile 的 `pnpm-workspace.yaml` 里加一行：

```yaml
minimumReleaseAge: 0
```

（不改也行：版本发布满 24 小时后，`dsh plugin --profile web add dsh-live2d-pet` 就能解析到最新版。）

### B. 本地路径

```bash
git clone https://github.com/ankesu/dsh-live2d-pet.git

# 在 DSH 的 profile 目录里
pnpm add file:/绝对路径/dsh-live2d-pet
```

### C. 直接拷贝

把仓库里的 `lib/`、`assets/`、`cordis.patch.yml`、`package.json` 放进 profile 的 `node_modules/dsh-live2d-pet/`，重启 DSH 生效。

## 配置

插件通过 `cordis.patch.yml` 插入，默认指向自带的 Haru 示例模型：

```yaml
- insert:
    - id: live2d-pet
      name: dsh-live2d-pet
      config:
        model: haru/haru_greeter_t03.model3.json   # 相对 assets/live2d/
        size: 320      # 显示边长（px）
        right: 24      # 距窗口右侧
        bottom: 20     # 距窗口底部
```

## 操作

| 操作 | 效果 |
| --- | --- |
| 左键拖拽 | 移动桌宠，位置持久化到 localStorage |
| 移动鼠标 | 视线 / 头部跟随 |
| 鼠标中键 | 抄起拖鞋（进入打击模式） |
| 打击模式中键 | 抽一记（动作 + 音效） |
| 右键 / Esc | 放下拖鞋 |
| 触摸拖动 | 移动端移动桌宠 |

## 自定义模型

1. 把模型目录放到 `assets/live2d/<model>/`
2. 目录里至少要有：`*.model3.json`、`*.moc3`、贴图、`physics3.json`、`pose3.json`，以及动作与表情文件
3. 配置里把 `model` 改成 `<model>/xxx.model3.json`
4. 拖鞋模式依赖模型内名为 `slipper` 的表情和名为 `hit` 的动作组；自备模型没有这两项时会安静失败（不影响普通使用），需要自己补上或在 `lib/client.js` 里改成你模型里的名字

## 源码与构建

- `lib/client.js` 是**预构建产物**，1.x 定制特性（移动端兼容、中键拖鞋）目前只存在于此产物中——安装直接用，不用构建。
- `src/client/index.ts` 是 0.x 上游源码，**未同步 1.x 特性**；请勿用它重新构建覆盖 `lib/client.js`。
- 宿主端 `src/index.ts` 与 `lib/index.mjs` 保持同步：负责注入 Cubism core、提供 `/pet/live2d/*` 静态路由与 `/pet/live2d/config`。

## 目录

```
lib/            预构建客户端 bundle + 宿主入口
src/            宿主源码（client 为 0.x 参考）
assets/live2d/  模型目录（自带 haru 示例）+ Cubism core
docs/           预览图
cordis.patch.yml
```

## 许可

MIT。Live2D Cubism Core © Live2D Inc.；自带的 Haru 示例模型版权归 Live2D Inc.，使用请遵循其官方许可。
