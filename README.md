# Xmas Tree Animation

冬夜极光粒子圣诞树 —— 一个基于 Three.js 的实时 3D 粒子圣诞树场景。

## 特点

- 单文件实现，所有脚本与样式全部内联，无需构建、无需依赖
- 极光光带与粒子圣诞树的实时渲染
- 自适应窗口尺寸，尊重系统的「减弱动效」偏好

## 运行

直接用浏览器打开 `index.html` 即可。

如果浏览器对本地文件有限制，起一个静态服务器：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 技术

- Three.js r185（已内联打包，MIT 协议）
- 原生 WebGL / Canvas，无额外框架

## 许可

Three.js 部分遵循 MIT 协议，版权归 Three.js Authors 所有。
