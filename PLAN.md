# 像素滤镜调色软件 — 项目计划

## 一、概述

基于 Qt（Qt6 + QML）实现一个类似"像素蛋糕"的实时滤镜选择与调色工具，支持摄像头实时预览、预设滤镜库、参数化调色（亮度/对比度/饱和度/色温/色调等），并支持自定义滤镜加载。

## 二、技术选型

| 模块 | 技术方案 |
|---|---|
| UI 框架 | Qt6 Quick (QML) — 利用 Qt Quick Controls 2 构建流畅界面 |
| 图像处理引擎 | OpenCV (cv::Mat) + Qt 的 QOpenGLWidget / QQuickPaintedItem |
| 滤镜实现 | OpenGL Shaders (GLSL) — 实时 GPU 加速 |
| 滤镜加载 | Qt 插件机制 (QLibrary) 或 JSON 配置驱动的 Shader 加载 |
| 相机采集 | Qt Multimedia (QCamera) 或 OpenCV VideoCapture |
| 构建工具 | CMake + Qt6 |
| 打包 | Qt Installer Framework |

## 三、项目结构

```
pixel-filter-app/
├── CMakeLists.txt
├── app/
│   ├── main.cpp
│   ├── AppWindow.qml
│   └── main.qml
├── core/
│   ├── imageprocessor.h/cpp        # 图像处理入口
│   ├── filterengine.h/cpp           # 滤镜管理 + 应用逻辑
│   ├── cameraengine.h/cpp           # 相机采集
│   └── parameter.h                  # 调色参数模型
├── filters/
│   ├── basefilter.h/cpp             # 滤镜基类
│   ├── filterregistry.h/cpp         # 滤镜注册中心
│   ├── presets/
│   │   ├── vintage.json
│   │   ├── noir.json
│   │   ├── warm.json
│   │   ├── cool.json
│   │   └── ...
│   └── shaders/
│       ├── vintage.frag
│       ├── noir.frag
│       └── ...
├── ui/
│   ├── FilterGrid.qml               # 滤镜选择网格
│   ├── AdjustPanel.qml              # 调色参数面板
│   ├── PreviewCanvas.qml            # 预览区域 (OpenGL)
│   └── Toolbar.qml                   # 顶部工具栏
├── resources/
│   ├── icons/
│   └── default_filters/
└── tests/
    └── ...
```

## 四、核心模块设计

### 4.1 滤镜引擎 (FilterEngine)
- 管理可用滤镜列表（内置 + 插件 + 用户自定义）
- 每种滤镜封装为一个 GLSL fragment shader
- 滤镜参数通过 uniform 传入 shader
- 支持滤镜组合（链式应用）

### 4.2 参数化调色
提供以下可调参数（每个参数带滑块 + 实时预览）：
- 亮度 (Brightness)
- 对比度 (Contrast)
- 饱和度 (Saturation)
- 色温 (Temperature: warm/cool)
- 色调 (Tint: green/magenta shift)
- 高光 (Highlights)
- 阴影 (Shadows)
- 伽马 (Gamma)

### 4.3 相机采集
- 使用 `QCamera` 采集实时帧
- 将帧转为 `cv::Mat` 或 `QImage` 传给处理管线
- 支持前置/后置、环境/前置镜像等

### 4.4 预览渲染
- 使用 `QOpenGLWidget` 或 QML 的 `ShaderEffect` 渲染
- 实时显示处理后画面，60 FPS 目标
- 支持拍照保存

### 4.5 滤镜加载机制
- **内置滤镜**：打包在资源中的 shader + JSON 配置
- **自定义滤镜**：从指定目录扫描 JSON + glsl 文件动态加载
- JSON 配置格式定义：滤镜名、shader 路径、参数列表、默认值、缩略图

### 4.6 插件系统（可选，Phase 2）
- 通过 `QPluginLoader` 加载外部 `.so` / `.dll`
- 插件实现 `IFilterPlugin` 接口
- 支持第三方开发自定义滤镜

## 五、UI/UX 设计

参考 Pixel Cake 的布局风格：
- **顶部**：工具栏（拍照、切换相机、保存）
- **中间**：全屏预览区域
- **底部**：水平滑动滤镜选择条（带缩略图 + 名称）
- **右侧/底部抽屉**：调色参数面板（展开/收起）
- 支持手指滑动切换滤镜（如果是桌面端用鼠标滚轮或 Tab 键）

## 六、实现阶段

### Phase 1 — 基础框架 (约 1-2 周)
- [ ] Qt6 + CMake 项目搭建
- [ ] QML 主窗口框架 + 布局
- [ ] Qt Multimedia 相机接入
- [ ] OpenGL 预览渲染管线
- [ ] GLSL shader 加载与渲染基础

### Phase 2 — 滤镜系统 (约 1-2 周)
- [ ] 滤镜基类 + JSON 配置加载
- [ ] 实现 10+ 预设滤镜 shader（vintage、noir、warm、cool、drama、lomo 等）
- [ ] 滤镜参数 uniform 传值
- [ ] 滤镜网格 UI + 切换动画

### Phase 3 — 调色面板 (约 1 周)
- [ ] 调色参数模型
- [ ] QML 调色面板 UI（滑块 + 数值显示）
- [ ] 参数实时联动（拖动即预览）
- [ ] 参数序列化/反序列化（保存/加载调色配置）

### Phase 4 — 拍照与导出 (约 3-5 天)
- [ ] 拍照功能（保存处理后帧）
- [ ] 导出为 JPG/PNG
- [ ] 分享功能（可选）

### Phase 5 — 插件 & 打磨 (约 1-2 周)
- [ ] 插件加载框架
- [ ] 用户自定义滤镜目录管理
- [ ] 性能优化（减少 GPU 拷贝）
- [ ] 打包 & 安装

## 七、关键依赖 & 资源

- Qt6 >= 6.5（包含 Qt Multimedia, Qt OpenGL）
- OpenCV >= 4.x（可选，CPU fallback）
- OpenGL 3.3+ / GLSL 330
- CMake >= 3.16

## 八、风险与注意事项

- 实时性能：GPU shader 方案是必须的，CPU 处理无法满足 60 FPS
- 跨平台：相机 API 在 macOS/Windows 上行为不同，需抽象层
- 滤镜兼容性：不同 shader 的参数数量和类型不同，需统一接口抽象

## 九、里程碑

| 节点 | 目标 |
|---|---|
| M1 | 基础框架跑通，摄像头预览正常 |
| M2 | 5+ 滤镜可用，滤镜切换流畅 |
| M3 | 调色面板完整，参数实时生效 |
| M4 | 拍照导出功能可用 |
| M5 | 插件系统 + 发布 |
