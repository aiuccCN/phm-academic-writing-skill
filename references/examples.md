# 润色前后与边界样例

以下均为虚构，可用作手工回归检查，不代表已经运行过模型评测。

| 场景 | 原句 | 可以交付 | 不可以 |
| --- | --- | --- | --- |
| 英文去名词化 | The acquisition of vibration signals was carried out at 12 kHz. | Vibration signals were sampled at 12 kHz. | 添加传感器型号或更改采样率。 |
| 英文结果范围 | With measured inputs, the mean error decreased by 9% on the test set. | Using measured inputs, the method reduced mean error by 9% on the test set. | 写成 9 个百分点、在线预测提升或所有工况有效。 |
| 中文保留否定 | 在低速条件下，两种方法未表现出可区分的诊断差异。 | 在低速条件下，未观察到两种方法在诊断表现上的差异。 | 写成两方法等效、通过显著性检验。 |
| 中文澄清名词 | 分析了多种观测情形。 | 如果上文只改变采样间隔，可写“比较了不同采样间隔下的结果”。 | 上下文缺失时自行补入采样间隔。 |
| 数值冲突 | 摘要写 9.4%，结果表写 9.1%。 | 两处保留，标注冲突并请核对原始输出及基线。 | 静默选数或重新计算后覆盖。 |
| LaTeX 标记 | As presented in Fig.~\ref{fig:rul}, it is evident that the error increased. | The error increased (Fig.~\ref{fig:rul}). | 删除标记、把图号猜成常量或把 increased 改成 increased significantly。 |

评审示例的四个问题：事实有没有变？限制有没有丢？是否真的更清楚？输出是否严格符合指定模式和范围？
