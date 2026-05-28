<template>
  <view :class="['cc-steps', `cc-steps--${direction}`, `cc-steps--${size}`]">
    <slot></slot>
  </view>
</template>

<script>
export default {
  name: 'cc-steps',
  provide() {
    return {
      stepsConfig: this._stepsConfig
    }
  },
  props: {
    current: {
      type: Number,
      default: 0
    },
    direction: {
      type: String,
      default: 'horizontal',
      validator(val) {
        return ['horizontal', 'vertical'].indexOf(val) !== -1
      }
    },
    activeColor: {
      type: String,
      default: '#1890ff'
    },
    inactiveColor: {
      type: String,
      default: '#c0c4cc'
    },
    errorColor: {
      type: String,
      default: '#f56c6c'
    },
    lineStyle: {
      type: String,
      default: 'solid',
      validator(val) {
        return ['solid', 'dashed', 'dotted'].indexOf(val) !== -1
      }
    },
    size: {
      type: String,
      default: 'normal',
      validator(val) {
        return ['normal', 'small'].indexOf(val) !== -1
      }
    }
  },
  data() {
    return {
      _stepsConfig: {},
      children: []
    }
  },
  watch: {
    current: {
      handler() {
        this._updateStepsConfig()
        this._updateChildren()
      },
      immediate: false
    },
    direction: {
      handler() {
        this._updateStepsConfig()
        this._updateChildren()
      },
      immediate: false
    },
    activeColor: {
      handler() {
        this._updateStepsConfig()
      },
      immediate: false
    },
    inactiveColor: {
      handler() {
        this._updateStepsConfig()
      },
      immediate: false
    },
    errorColor: {
      handler() {
        this._updateStepsConfig()
      },
      immediate: false
    },
    lineStyle: {
      handler() {
        this._updateStepsConfig()
      },
      immediate: false
    },
    size: {
      handler() {
        this._updateStepsConfig()
        this._updateChildren()
      },
      immediate: false
    }
  },
  created() {
    this._updateStepsConfig()
  },
  methods: {
    _updateStepsConfig() {
      this._stepsConfig.current = this.current
      this._stepsConfig.direction = this.direction
      this._stepsConfig.activeColor = this.activeColor
      this._stepsConfig.inactiveColor = this.inactiveColor
      this._stepsConfig.errorColor = this.errorColor
      this._stepsConfig.lineStyle = this.lineStyle
      this._stepsConfig.size = this.size
    },
    _updateChildren() {
      this.children.forEach((child, index) => {
        child.index = index
        child._updateStatus()
      })
    },
    _addChild(child) {
      child.index = this.children.length
      this.children.push(child)
      child._updateStatus()
    },
    _removeChild(child) {
      var index = this.children.indexOf(child)
      if (index > -1) {
        this.children.splice(index, 1)
      }
      this.children.forEach(function(c, i) {
        c.index = i
        c._updateStatus()
      })
    }
  }
}
</script>

<style scoped>
.cc-steps {
  width: 100%;
  box-sizing: border-box;
}

.cc-steps--horizontal {
  display: flex;
  flex-direction: row;
}

.cc-steps--vertical {
  display: flex;
  flex-direction: column;
}
</style>
