# 项目参考

植物大战僵尸反汇编源码位于：

```text
D:\PVZ\research\self\coding\code\refer\PlantsVsZombies-decompilation
```

## 交接约定

- `Jack`、`Enter`、`Zomboni` 是三套模拟器；核心实现在 `inc/tools/*.hpp`，同名目录中的 `*_cpp_1_0.cpp` 是现有主入口。
- `Jack/record_replay` 和 `Zomboni/record_replay` 是伤害 CSV 批量复现流程，命令统一为 `build`、`run`、`calc`；浅层公共逻辑位于 `utils/record_replay_common.py`。
- 涉及游戏机制时，以以上反汇编源码为依据，并核对更新顺序、边界比较和 C++ 浮点类型；若反汇编与本项目常量不一致，必须明确指出。
- 修改应保持最小 diff，不主动重排或格式化原文件，不添加旧格式兼容、防御性分支或额外抽象；保留工作区中用户已有的未提交改动。
