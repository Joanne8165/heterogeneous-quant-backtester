# Heterogeneous Quant Backtester

用历史日收盘价回测多只股票的移动平均线策略。Python 负责行情、信号、交易成本和组合收益，C++17 扩展通过 pybind11 接收价格矩阵，在 CPU 上按股票并行计算移动平均线（MA）。仓库还提供 CUDA 实现，用于对比普通传输、页锁定内存和输入数据常驻显存三种方式。

## 构建

以下命令适用于 Linux 或 WSL2 的 Bash，在仓库根目录执行。默认构建环境使用 Python 3.9–3.11 及其开发头文件、支持 C++17 和 OpenMP 的 GCC、CMake 3.18 或以上版本，以及带 `nvcc` 的 CUDA Toolkit（项目开发环境为 CUDA 11.8 或以上）。默认选项启用 AVX2，CUDA 编译目标为计算能力 8.6。当前扩展直接引用 CUDA 函数，运行 CPU 示例也需要先构建完整扩展。

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -Dpybind11_DIR="$(python -m pybind11 --cmakedir)"
cmake --build build --parallel
PYTHONPATH=build python -c "import finance_calc_core; print(finance_calc_core.__file__)"
```

## 运行

| 用途 | 命令 |
| --- | --- |
| 运行 MA20 示例，输出策略与买入持有基准的收益、回撤曲线 | `python examples/run_backtest.py` |
| 打开交互页面 | `python -m pip install streamlit`，然后运行 `python -m streamlit run examples/app.py` |
| 对比 Pandas 和 C++/NumPy 的批量回测耗时 | `python benchmarks/ultimate_benchmark.py` |
| 对比 CPU 与 CUDA 的计算及传输方式 | `python benchmarks/benchmark_cuda_full.py` |

命令行示例请求 10 只股票近 3 年的日线行情，下载失败时改用仿真价格，并在终端提示数据来源。生成的图表保存在 `docs/plots/portfolio_equity_curve.png`。网页使用仿真价格，可调整股票数、天数、均线窗口、手续费率和滑点率。当前页面上的 CPU/GPU 选项都进入 CPU 回测路径，CUDA 的独立调用见基准脚本。

## 回测规则

每只股票占价格矩阵的一行，交易日沿列排列。C++ 先算出第一个窗口的价格之和，随后每前进一天就减去移出窗口的价格，加上当天收盘价，得到新的均线。不同股票可以交给不同的 OpenMP 线程。

Python 策略在收盘价高于均线时给出持仓信号，前 `window` 个交易日的信号设为零。回测用前一日信号乘以当天收盘到收盘的涨跌幅，再按仓位变化扣除固定比例的手续费和滑点。各股票收益等权汇总，生成组合净值、最大回撤和夏普比率。这个收益模型采用日线价格，实际开盘成交价和订单簿排队均未建模。

## 阅读源码与性能结果

- [数据和回测流程](pyquant/)包含行情读取、策略、回测执行和绩效统计。
- [C++ 计算核心](cpp_core/src/data_struct_soa.cpp)包含滚动均线、OpenMP 批处理、SIMD 实验接口和 Python 绑定。
- [CUDA 算子](cpp_core/src/ma_kernel.cu)实现 GPU 计算及内存管理。输入数据可以在多次调用间驻留显存，每次计算完成后仍会把结果传回主机。
- [基准脚本](benchmarks/)使用仿真数据。`ultimate_benchmark.py` 对 2,000 只股票、1,000 个交易日的 MA20、信号和平移后的等权收益计时，排除数据生成、交易成本、绘图和网页渲染。两条路径在第一个完整窗口的信号处理上相差一天，计时结果不能用于验证两者的收益完全一致。
- [开发记录](docs/)保留了项目各阶段的实现和实验。原仓库记录的一次上述规模测试中，Pandas 用时 181.92 ms，C++/NumPy 用时 26.53 ms，约为 6.86 倍加速。具体耗时取决于硬件、线程设置和数据规模。
- [早期实验脚本](python/)保留开发过程中用于单项验证和性能分析的版本。主回测和网页入口分别位于 `examples/run_backtest.py` 和 `examples/app.py`。
