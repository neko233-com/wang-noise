# wang-noise

[English](README.md) | 简体中文

确定性 Value Noise、FBM 与 Worley 噪声。

## API

- `Value`/`Fbm`/`Worley` 带种子确定性采样
- 基于整数哈希，无全局状态
- Value 返回 [-1, 1]；正有限增益与频率的 fBm 为加权平均；Worley 返回非负 F1 距离

## 测试

```bash
CWANG=0 wang test tests/*.test.wang
CWANG=0 wang test --native tests/*.test.wang
```
