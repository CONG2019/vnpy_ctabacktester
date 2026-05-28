# VeighNa框架的CTA投研模块

<p align="center">
  <img src ="https://vnpy.oss-cn-shanghai.aliyuncs.com/vnpy-logo.png"/>
</p>

<p align="center">
    <img src ="https://img.shields.io/badge/version-1.3.0-blueviolet.svg"/>
    <img src ="https://img.shields.io/badge/platform-windows|linux|macos-yellow.svg"/>
    <img src ="https://img.shields.io/badge/python-3.10|3.11|3.12|3.13-blue.svg" />
    <img src ="https://img.shields.io/github/license/vnpy/vnpy.svg?color=orange"/>
</p>

## 说明

图形化CTA策略回测模块，基于用户友好的图形界面实现简洁易用的数据下载、历史回测和参数优化等投研功能。

## 安装

安装环境推荐基于4.0.0版本以上的【[**VeighNa Studio**](https://www.vnpy.com)】。

直接使用pip命令：

```
pip install vnpy_ctabacktester
```

或者下载源代码后，解压后在cmd中运行：

```
pip install .
```

## 主要修改说明

本版本对原始 vnpy_ctabacktester 做了以下增强：

### K线图表重写

将 K 线图表从 `vnpy.chart`（pyqtgraph）替换为 `vnpy_kline`（pyecharts/ECharts），由 `QWebEngineView` 渲染。

- **策略周期感知的 Bar 合成**：读取策略 `bar_window` 参数，自动将数据库中的 1 分钟 Bar 合成为策略运行的 K 线周期，也可通过自定义指标 `_bars` 使用策略实际收到的 Bar
- **交互式图表**：ECharts 缩放、平移、十字光标显示价格
- **交易标记**：盈利/亏损用红/绿色虚线 + 三角形标记，鼠标悬停显示价格和手数信息
- **自定义技术指标**：策略通过 `self.custom_indicators` 字典输出自定义指标线，自动叠加到图表副图，颜色自动分配

  示例（策略中实现）：

  ```python
  from copy import copy

  class MyStrategy(CtaTemplate):

      def on_init(self):
          self.custom_indicators = {}

      def on_xmin_bar(self, bar: BarData):
          self.cancel_all()

          am = self.am
          am.update_bar(bar)
          if not am.inited:
              return

          # 输出自定义指标（值列表需与当前周期 Bar 一一对齐）
          fast_ma = am.sma(5, array=True)
          slow_ma = am.sma(20, array=True)
          self.custom_indicators["快线"] = list(fast_ma)
          self.custom_indicators["慢线"] = list(slow_ma)

          # 可选：存储实际收到的 Bar 用于 K 线显示（确保图表与策略使用同一批数据）
          # self.custom_indicators.setdefault("_bars", []).append(copy(bar))
  ```
- **紧凑布局**：Qt 图例合并为单行富文本，HTML 充满对话框可视区域无滚动条

### 回测结果持久化修复

修复了多趟回测时统计结果复用第一趟数据的 bug（`BacktestingEngine.daily_df` 在 `clear_data()` 中未被重置，第二趟无成交时返回旧数据）。

### 其他

- 新增 `engine.get_interval()` / `engine.get_strategy_setting()` / `engine.get_custom_indicators()` 接口
- `BacktesterChart.set_data()` 增加 `.to_numpy()` 避免 KeyError
