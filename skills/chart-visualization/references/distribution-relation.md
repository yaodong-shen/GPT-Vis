# 分布与关系

下列配置继承主 Skill 的通用字段，代码块只列出各图表的数据和特有参数。

## `scatter`

```ts
{
  type: 'scatter';
  data: { x: number; y: number; group?: string; size?: number; label?: string | number }[];
  axisXTitle?: string;
  axisYTitle?: string;
  label?: boolean | { format: string };
}
```

`group` 用于区分点的类别系列。`size` 可填人数等有限正观测量，点面积按原值成比例，不要先转成半径。缺失、无效或所有有效值相等时使用普通散点大小；`style.mark.point.size` 仍是点的像素样式，不是数据量。

### 类目散点和哑铃图

类目散点也使用 `{ x, y, group?, size? }`。`x` 始终是有限数字，类目固定写入 `y` 并逐行排列。`y` 使用字符串时不转换数字字符串，也不能与数字混用；全是数字时仍为普通数值散点。`axisXTitle` 和 `axisYTitle` 分别对应实际横轴与纵轴。

```json
{
  "type": "scatter",
  "data": [
    { "x": 0.35, "y": "华东 App", "group": "发现", "sample": 3100 },
    { "x": 0.42, "y": "华东 App", "group": "验证" },
    { "x": 0.3, "y": "沉默用户", "group": "发现", "sample": 1250 },
    { "x": 0.3, "y": "沉默用户", "group": "验证" }
  ],
  "annotations": [
    { "type": "dumbbell" },
    { "type": "sideColumns", "columns": [{ "field": "sample", "title": "样本数" }] }
  ],
  "label": { "format": ".0%" }
}
```

- `dumbbell` 对同类目恰好两个不同 `group` 的观测连线；缺失或配对不明确时只画点。相等的端点沿类目方向错开，不连线，数值不变。
- 顶层 `label` 默认关闭，用 `true` 或 `{ "format": ".0%" }` 开启。各点可用 `data[].label` 提供文本或数值，不填时类目散点取 `x`，数值散点取 `y`；空字符串隐藏该点标签。`format` 只格式化数值。
- `sideColumns.columns` 用于样本量、投入、收入等类目级信息。每列写 `{ "field": "sample", "title": "样本数" }`；每个类目、字段只显示唯一的有效值，冲突时留空。附列在右侧按行对齐，空间不足时只在 Tooltip 中显示。排序或过滤应先更新 `data`。
- 类目散点的 `mean`、`median`、`quantile` 和固定 `target` 省略 `axis` 时使用唯一的数值轴 `x`；明确指定类目轴 `y` 时不画标注。
- 使用严格 JSON。比较实际值与目标刻线时改用 [`bullet`](trend-comparison.md#bullet)。

## `histogram`

```ts
{
  type: 'histogram';
  data: number[];
  binNumber?: number;
  axisXTitle?: string;
  axisYTitle?: string;
}
```

传入原始连续样本，不要传入已经聚合的 `{区间, 频数}` 数据。

## `heatmap`

```ts
{
  type: 'heatmap';
  data: { row: string; column: string; value: number | null; label?: string }[];
  label?: DataLabelConfig;
  axisXTitle?: string;
  axisYTitle?: string;
}
```

每个行列组合传一条记录。`value` 传已计算的统计量（如 z 值、贡献金额或相关系数），同图有正负值时以 0 为中心对称着色。用 `data[].label` 写单元格文本，`\n` 显式换行。未提供文本时显示按顶层 `label` 格式化的 `value`；顶层 `label: false` 隐藏所有单元格数据标签，不隐藏标注。标签放不下时会整段隐藏。悬浮提示只显示行、列和原始 `value`。缺失组合省略或令 `value` 为 `null`，不要补零；`null` 会保留对应行列。行和列按首次出现顺序排列。

需要强调已有单元格时，用 `annotations: [{ type: 'highlight', data: { row, column } }]`。也可传目标数组；默认只强调描边，不改底色或淡化其他格。用 `style.stroke` 和 `style.lineWidth` 指定描边样式。计算标注的支持范围与角标显示规则见[标注参考](annotations.md)。

## `boxplot` / `violin`

```ts
{
  type: 'boxplot' | 'violin';
  data: { category: string; value: number; group?: string }[];
  axisXTitle?: string;
  axisYTitle?: string;
  style?: ThemeStyle & { startAtZero?: boolean };
}
```

每个 `category` 应包含多条原始样本；`group` 用于同一分类下进一步分组。

## `radar`

```ts
{
  type: 'radar';
  data: { name: string; value: number; group?: string }[];
  align?: boolean;
}
```

同一 `group` 表示一个对比对象。`align: true` 让各维度共享同一最大值，适合比较绝对量级。

## `venn`

```ts
{
  type: 'venn';
  data: {
    sets: string | string[];
    value: number;
    label?: string;
  }[];
}
```

JSON 优先使用数组表达交集，例如 `"sets": ["A", "B"]`。

`style.startAtZero` 仅用于上述支持它的图表的单图配置，控制数值轴是否从零开始；不属于 ThemeSpec 的视觉样式字段。
