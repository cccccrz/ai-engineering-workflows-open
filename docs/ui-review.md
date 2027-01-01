# UI/UX 设计与验收

目的：减少认知负担，提高可读性、反馈、性能与可访问性。Apple Human Interface Guidelines 是设计参考，而非要求复制 iOS 或引入玻璃特效。

## 信息层级
- 明确页面主要任务；主操作容易发现，辅助操作收起。
- 同一操作尽量只有一个清晰入口，使用一致语言。
- 移动端应支持按实际使用流程快速访问核心内容；避免文字、图表与按钮碰撞。

## 交互
- 用一致的触控目标（常用基准约 44×44 CSS px）、可见反馈、易按按钮。
- 输入字号和布局照顾移动浏览器，验证窄屏、横屏、触控与键盘。
- 页面切换、展开/折叠后保留合理焦点与滚动位置；支持 reduced motion。
- 不以动画、模糊背景、数字滚动造成冗余或降低阅读性能。

## 技术取舍
现有样式与原生 CSS 优先。只有具体需求和实际收益才引入依赖；先核对技术栈、许可证、维护、性能与可访问性。在线/离线功能不能因特效失效。

## 验收
选定具体真实场景，记录修改前后的布局、主要操作、响应与数据保护。在桌面和移动尺寸验证；模拟浏览器不能声称已通过真实设备测试。必要时做键盘、减少动画、低网速或离线检查。

来源参考：[Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)；[Motion](https://github.com/motiondivision/motion)；[dnd kit](https://github.com/clauderic/dnd-kit)；[Flexoki](https://github.com/kepano/flexoki)；[Bézier Easing](https://github.com/gre/bezier-easing)。
