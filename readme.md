# cc-steps 步骤条

> 支持 Vue2/Vue3，支持小程序、App、H5 的步骤条组件

## 平台兼容性

| App(Vue) | App(nvue) | H5  | 微信小程序 | 支付宝小程序 | 百度小程序 | 字节小程序 | QQ小程序 |
|----------|-----------|-----|----------|------------|----------|----------|---------|
| ✓        | ✗         | ✓   | ✓        | ✓          | ✓        | ✓        | ✓       |

## 基本用法

```html
<cc-steps :current="1">
  <cc-step title="步骤一"></cc-step>
  <cc-step title="步骤二"></cc-step>
  <cc-step title="步骤三"></cc-step>
</cc-steps>
```

## 纵向布局

```html
<cc-steps :current="1" direction="vertical">
  <cc-step title="步骤一" description="描述文字"></cc-step>
  <cc-step title="步骤二" description="描述文字"></cc-step>
  <cc-step title="步骤三" description="描述文字"></cc-step>
</cc-steps>
```

## 自定义颜色

```html
<cc-steps :current="2" active-color="#52c41a" error-color="#f5222d">
  <cc-step title="完成"></cc-step>
  <cc-step title="进行中"></cc-step>
  <cc-step title="等待"></cc-step>
</cc-steps>
```

## 错误状态

```html
<cc-steps :current="1">
  <cc-step title="步骤一"></cc-step>
  <cc-step title="步骤二" status="error" description="发生错误"></cc-step>
  <cc-step title="步骤三"></cc-step>
</cc-steps>
```

## 虚线连接线

```html
<cc-steps :current="1" line-style="dashed">
  <cc-step title="步骤一"></cc-step>
  <cc-step title="步骤二"></cc-step>
  <cc-step title="步骤三"></cc-step>
</cc-steps>
```

## 小尺寸

```html
<cc-steps :current="1" size="small">
  <cc-step title="步骤一"></cc-step>
  <cc-step title="步骤二"></cc-step>
  <cc-step title="步骤三"></cc-step>
</cc-steps>
```

## 自定义插槽

```html
<cc-steps :current="1">
  <cc-step title="步骤一">
    <template #icon>
      <text style="color: #52c41a;">★</text>
    </template>
  </cc-step>
  <cc-step title="步骤二">
    <template #description>
      <text style="color: #f56c6c;">自定义描述</text>
    </template>
  </cc-step>
  <cc-step title="步骤三"></cc-step>
</cc-steps>
```

## cc-steps 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| current | Number | 0 | 当前步骤索引，从0开始 |
| direction | String | 'horizontal' | 布局方向，可选值：horizontal / vertical |
| activeColor | String | '#1890ff' | 进行中/已完成步骤颜色 |
| inactiveColor | String | '#c0c4cc' | 等待步骤颜色 |
| errorColor | String | '#f56c6c' | 错误步骤颜色 |
| lineStyle | String | 'solid' | 连接线样式，可选值：solid / dashed / dotted |
| size | String | 'normal' | 尺寸，可选值：normal / small |

## cc-step 属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| title | String | '' | 步骤标题 |
| description | String | '' | 步骤描述 |
| status | String | '' | 手动指定状态，可选值：wait / process / finish / error。不传则根据 current 自动推断 |
| icon | String | '' | 自定义图标类名 |

## cc-step 插槽

| 名称 | 说明 |
|------|------|
| icon | 自定义图标内容 |
| title | 自定义标题内容 |
| description | 自定义描述内容 |
| default | 完全自定义步骤内容（仅纵向布局生效） |
