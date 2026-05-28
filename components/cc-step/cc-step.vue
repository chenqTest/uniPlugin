<template>
  <view
    :class="[
      'cc-step',
      `cc-step--${direction}`,
      `cc-step--${size}`,
      `cc-step--${currentStatus}`,
      { 'cc-step--last': isLast }
    ]"
  >
    <!-- 横向布局 -->
    <view v-if="direction === 'horizontal'" class="cc-step__wrapper cc-step__wrapper--horizontal">
      <view class="cc-step__head cc-step__head--horizontal">
        <view
          v-if="!isFirst"
          :class="['cc-step__line', 'cc-step__line--before']"
          :style="lineBeforeStyle"
        ></view>
        <view :class="['cc-step__node-wrap', `cc-step__node-wrap--${currentStatus}`]" :style="wrapStyle">
          <view :class="['cc-step__node', `cc-step__node--${currentStatus}`]" :style="nodeStyle">
            <slot v-if="$slots.icon" name="icon"></slot>
            <view v-else-if="currentStatus === 'finish'" class="cc-step__icon cc-step__icon--finish">
              <view class="cc-step__check"></view>
            </view>
            <view v-else-if="currentStatus === 'error'" class="cc-step__icon cc-step__icon--error">
              <view class="cc-step__cross">
                <view class="cc-step__cross-line cc-step__cross-line--left"></view>
                <view class="cc-step__cross-line cc-step__cross-line--right"></view>
              </view>
            </view>
            <text v-else :class="['cc-step__num', `cc-step__num--${currentStatus}`]">{{ index + 1 }}</text>
          </view>
        </view>
        <view
          v-if="!isLast"
          :class="['cc-step__line', 'cc-step__line--after']"
          :style="lineAfterStyle"
        ></view>
      </view>
      <view class="cc-step__content cc-step__content--horizontal">
        <view :class="['cc-step__title', `cc-step__title--${currentStatus}`]" :style="titleStyle">
          <slot v-if="$slots.title" name="title"></slot>
          <text v-else>{{ title }}</text>
        </view>
        <view v-if="description || $slots.description" :class="['cc-step__desc', `cc-step__desc--${currentStatus}`]">
          <slot v-if="$slots.description" name="description"></slot>
          <text v-else>{{ description }}</text>
        </view>
      </view>
    </view>

    <!-- 纵向布局 -->
    <view v-if="direction === 'vertical'" class="cc-step__wrapper cc-step__wrapper--vertical">
      <view class="cc-step__head cc-step__head--vertical">
        <view :class="['cc-step__node-wrap', `cc-step__node-wrap--${currentStatus}`]" :style="wrapStyle">
          <view :class="['cc-step__node', `cc-step__node--${currentStatus}`]" :style="nodeStyle">
            <slot v-if="$slots.icon" name="icon"></slot>
            <view v-else-if="currentStatus === 'finish'" class="cc-step__icon cc-step__icon--finish">
              <view class="cc-step__check"></view>
            </view>
            <view v-else-if="currentStatus === 'error'" class="cc-step__icon cc-step__icon--error">
              <view class="cc-step__cross">
                <view class="cc-step__cross-line cc-step__cross-line--left"></view>
                <view class="cc-step__cross-line cc-step__cross-line--right"></view>
              </view>
            </view>
            <text v-else :class="['cc-step__num', `cc-step__num--${currentStatus}`]">{{ index + 1 }}</text>
          </view>
        </view>
        <view
          v-if="!isLast"
          :class="['cc-step__line', 'cc-step__line--vertical-after']"
          :style="lineAfterStyle"
        ></view>
      </view>
      <view class="cc-step__content cc-step__content--vertical">
        <view :class="['cc-step__title', `cc-step__title--${currentStatus}`]" :style="titleStyle">
          <slot v-if="$slots.title" name="title"></slot>
          <text v-else>{{ title }}</text>
        </view>
        <view v-if="description || $slots.description" :class="['cc-step__desc', `cc-step__desc--${currentStatus}`]">
          <slot v-if="$slots.description" name="description"></slot>
          <text v-else>{{ description }}</text>
        </view>
        <slot></slot>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  name: 'cc-step',
  inject: {
    stepsConfig: {
      default: function() {
        return {}
      }
    }
  },
  props: {
    title: {
      type: String,
      default: ''
    },
    description: {
      type: String,
      default: ''
    },
    status: {
      type: String,
      default: '',
      validator(val) {
        return !val || ['wait', 'process', 'finish', 'error'].indexOf(val) !== -1
      }
    },
    icon: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      index: -1
    }
  },
  computed: {
    direction() {
      return this.stepsConfig.direction || 'horizontal'
    },
    size() {
      return this.stepsConfig.size || 'normal'
    },
    currentStatus() {
      if (this.status) {
        return this.status
      }
      var current = this.stepsConfig.current || 0
      if (this.index < current) {
        return 'finish'
      } else if (this.index === current) {
        return 'process'
      } else {
        return 'wait'
      }
    },
    isFirst() {
      return this.index === 0
    },
    isLast() {
      var parent = this.$parent
      if (parent && parent.children) {
        return this.index === parent.children.length - 1
      }
      return false
    },
    nodeStyle() {
      var style = {}
      if (this.currentStatus === 'finish' || this.currentStatus === 'process') {
        style.backgroundColor = this.stepsConfig.activeColor || '#1890ff'
      } else if (this.currentStatus === 'error') {
        style.backgroundColor = this.stepsConfig.errorColor || '#f56c6c'
      } else {
        style.borderColor = this.stepsConfig.inactiveColor || '#c0c4cc'
      }
      return style
    },
    wrapStyle() {
      var style = {}
      if (this.currentStatus === 'process') {
        var color = this.stepsConfig.activeColor || '#1890ff'
        style.backgroundColor = this._hexToRgba(color, 0.15)
      }
      return style
    },
    titleStyle() {
      var style = {}
      if (this.currentStatus === 'finish' || this.currentStatus === 'process') {
        style.color = this.stepsConfig.activeColor || '#1890ff'
      } else if (this.currentStatus === 'error') {
        style.color = this.stepsConfig.errorColor || '#f56c6c'
      }
      return style
    },
    lineBeforeStyle() {
      var style = {}
      var lineStyle = this.stepsConfig.lineStyle || 'solid'
      style.borderTopStyle = lineStyle
      if (this.currentStatus === 'finish' || this.currentStatus === 'process') {
        style.borderTopColor = this.stepsConfig.activeColor || '#1890ff'
      } else {
        style.borderTopColor = this.stepsConfig.inactiveColor || '#c0c4cc'
      }
      return style
    },
    lineAfterStyle() {
      var style = {}
      var lineStyle = this.stepsConfig.lineStyle || 'solid'
      if (this.direction === 'horizontal') {
        style.borderTopStyle = lineStyle
        if (this.currentStatus === 'finish') {
          style.borderTopColor = this.stepsConfig.activeColor || '#1890ff'
        } else {
          style.borderTopColor = this.stepsConfig.inactiveColor || '#c0c4cc'
        }
      } else {
        style.borderLeftStyle = lineStyle
        if (this.currentStatus === 'finish') {
          style.borderLeftColor = this.stepsConfig.activeColor || '#1890ff'
        } else {
          style.borderLeftColor = this.stepsConfig.inactiveColor || '#c0c4cc'
        }
      }
      return style
    }
  },
  mounted() {
    var parent = this.$parent
    if (parent && parent.name === 'cc-steps' && parent._addChild) {
      parent._addChild(this)
    }
  },
  beforeDestroy() {
    var parent = this.$parent
    if (parent && parent.name === 'cc-steps' && parent._removeChild) {
      parent._removeChild(this)
    }
  },
  beforeUnmount() {
    var parent = this.$parent
    if (parent && parent.name === 'cc-steps' && parent._removeChild) {
      parent._removeChild(this)
    }
  },
  methods: {
    _updateStatus() {
      this.$forceUpdate()
    },
    _hexToRgba(hex, alpha) {
      var r = 0, g = 0, b = 0
      if (hex.length === 4) {
        r = parseInt(hex[1] + hex[1], 16)
        g = parseInt(hex[2] + hex[2], 16)
        b = parseInt(hex[3] + hex[3], 16)
      } else if (hex.length === 7) {
        r = parseInt(hex.substring(1, 3), 16)
        g = parseInt(hex.substring(3, 5), 16)
        b = parseInt(hex.substring(5, 7), 16)
      }
      return 'rgba(' + r + ',' + g + ',' + b + ',' + alpha + ')'
    }
  }
}
</script>

<style scoped>
.cc-step {
  flex: 1;
  box-sizing: border-box;
}

.cc-step--horizontal.cc-step--last {
  flex: none;
}

.cc-step__wrapper--horizontal {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.cc-step__head--horizontal {
  display: flex;
  flex-direction: row;
  align-items: center;
  width: 100%;
  box-sizing: border-box;
}

.cc-step__content--horizontal {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 8rpx;
  text-align: center;
}

.cc-step__wrapper--vertical {
  display: flex;
  flex-direction: row;
}

.cc-step__head--vertical {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
}

.cc-step__content--vertical {
  display: flex;
  flex-direction: column;
  margin-left: 16rpx;
  padding-bottom: 24rpx;
  flex: 1;
}

.cc-step--last .cc-step__content--vertical {
  padding-bottom: 0;
}

/* ========== 节点包裹层（模拟发光） ========== */
.cc-step__node-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  flex-shrink: 0;
  box-sizing: border-box;
}

.cc-step--normal .cc-step__node-wrap {
  width: 56rpx;
  height: 56rpx;
  padding: 4rpx;
}

.cc-step--small .cc-step__node-wrap {
  width: 44rpx;
  height: 44rpx;
  padding: 4rpx;
}

/* ========== 节点 ========== */
.cc-step__node {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  flex-shrink: 0;
  box-sizing: border-box;
  width: 100%;
  height: 100%;
}

.cc-step--normal .cc-step__node--wait {
  border-width: 2rpx;
  border-style: solid;
}

.cc-step--small .cc-step__node--wait {
  border-width: 2rpx;
  border-style: solid;
}

/* ========== 节点内图标/数字 ========== */
.cc-step__num {
  font-size: 24rpx;
  line-height: 1;
}

.cc-step--small .cc-step__num {
  font-size: 20rpx;
}

.cc-step__num--process {
  color: #ffffff;
}

.cc-step__num--wait {
  color: #c0c4cc;
}

/* 勾号图标 */
.cc-step__icon--finish {
  display: flex;
  align-items: center;
  justify-content: center;
}

.cc-step__check {
  width: 16rpx;
  height: 10rpx;
  border-left: 4rpx solid #ffffff;
  border-bottom: 4rpx solid #ffffff;
  transform: rotate(-45deg);
  margin-top: -4rpx;
}

.cc-step--small .cc-step__check {
  width: 12rpx;
  height: 8rpx;
  border-left-width: 3rpx;
  border-bottom-width: 3rpx;
  margin-top: -2rpx;
}

/* 叉号图标（使用 view 元素，兼容小程序） */
.cc-step__icon--error {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.cc-step__cross {
  position: relative;
  width: 20rpx;
  height: 20rpx;
}

.cc-step__cross-line {
  position: absolute;
  width: 20rpx;
  height: 4rpx;
  background-color: #ffffff;
  top: 50%;
  left: 50%;
  border-radius: 2rpx;
}

.cc-step__cross-line--left {
  transform: translate(-50%, -50%) rotate(45deg);
}

.cc-step__cross-line--right {
  transform: translate(-50%, -50%) rotate(-45deg);
}

.cc-step--small .cc-step__cross {
  width: 14rpx;
  height: 14rpx;
}

.cc-step--small .cc-step__cross-line {
  width: 14rpx;
  height: 3rpx;
}

/* ========== 连接线 ========== */
.cc-step__line {
  flex: 1;
  box-sizing: border-box;
}

.cc-step__line--before,
.cc-step__line--after {
  border-top-width: 2rpx;
  min-width: 24rpx;
}

.cc-step__line--vertical-after {
  border-left-width: 2rpx;
  min-height: 40rpx;
  flex: 0 0 auto;
}

/* ========== 标题 ========== */
.cc-step__title {
  font-size: 28rpx;
  color: #303133;
  line-height: 1.4;
}

.cc-step--small .cc-step__title {
  font-size: 24rpx;
}

.cc-step__title--wait {
  color: #c0c4cc;
}

.cc-step__title--process {
  font-weight: bold;
}

.cc-step__title--error {
  font-weight: bold;
}

/* ========== 描述 ========== */
.cc-step__desc {
  font-size: 24rpx;
  color: #909399;
  line-height: 1.4;
  margin-top: 4rpx;
}

.cc-step--small .cc-step__desc {
  font-size: 20rpx;
}

.cc-step__desc--wait {
  color: #c0c4cc;
}
</style>
