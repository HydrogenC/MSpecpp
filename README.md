# MSpecpp

MSpecpp 是一个用 Avalonia 和 .NET 8 编写的 Windows 桌面工具，用来逐个样本查看、筛选和导出 Bruker Flex 质谱。

<table width="100%">
  <tr>
    <td width="50%" valign="top"><img src="docs/images/overview.png" width="100%" alt="MSpecpp 主界面，左侧是样本列表，右侧是待筛选的质谱"></td>
    <td width="50%" valign="top"><img src="docs/images/peak-table.png" width="100%" alt="峰表列出每个峰的 m/z 和强度"></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/images/peak-labels.png" width="100%" alt="谱图上标出了多个峰的 m/z"></td>
  </tr>
</table>

## 主要功能

- **对比同组质谱**。同一样本的谱图共用坐标范围。在横轴上滚动缩放、拖动平移，双击恢复完整范围。
- **找峰和看峰表**。可调整检测窗口和信噪比阈值，谱图标注视野内的强峰，**Mass Table** 列出检出的峰及其 m/z 和强度。
- **按评分挑谱**。可按各条谱的平均强度与组内均值的接近程度排序，也可按平均强度、均方根（RMS）、标准差或峰数排序。**Select Top** 按目标数量勾选排名靠前的谱。

## 技术细节

- **Bruker 数据读取**。按 `acqu` 指定的字节序读取 `fid` 中的 32 位强度值，由采样延迟和间隔计算飞行时间，再用 `ML1`、`ML2`、`ML3` 或 `NTBCal` 参数换算为 m/z。
- **峰检测**。用单调队列维护滑动窗口内的强度最大值，窗口半宽以采样点数计。候选峰须是窗口内的最大值，且强度超过 `SNR × 噪声`。噪声取强度相对均值的绝对偏差中位数，再乘以 `1.4826`。
- **线段树绘图**。每条谱的强度建一棵线段树，以 `O(log n)` 查询区间最小值和最大值。绘图时按屏幕横向划分 m/z 区间，用区间极值保留压缩显示时的窄峰。平移或缩放后，按同组质谱在视野内的最大强度统一调整纵轴。谱图的位图滚出视野后释放。

## 数据目录

用 **Open Folder** 打开数据根目录。程序会把每个直接子目录都列为一个样本。每条谱需要同时有 `1Ref/acqu` 和 `1Ref/fid`。

```text
data/
└── sample-01/
    └── spectrum-01/
        └── 1Ref/
            ├── acqu
            └── fid
```

谱目录也可以在样本目录内再嵌套一层。同一样本内使用统一的目录层级。

## 筛选和导出

1. 在 **Folders** 里选一个样本。要看峰表或按峰数排序，请在打开样本前开启 **Show Peaks**。
2. 手动勾选要保留的谱，或设置 **Target Count** 和 **Scoring Criteria** 后点 **Select Top**。
3. 点 **Confirm** 将勾选和确认状态保存到数据根目录下的 `MSpecpp.json`，并切到下一个样本（如果有）。下次打开同一目录时会恢复这些状态。
4. 点 **Export Txt** 并选择输出目录。所有勾选的谱都会导出，包括尚未确认的样本中的勾选项。

每条谱导出为一个 `<样本名>_<序号>.txt` 文件，可用 **Export Prefix** 加前缀。同名文件会被覆盖。文件包含完整谱，每行是以空格分隔的 `m/z` 和强度，无表头。

## 从源码运行

在 Windows 上安装 .NET 8 SDK。从仓库根目录启动程序。

```powershell
dotnet run --project MSpecpp.Desktop
```

以下命令生成自带 .NET 运行时的 Windows x64 版本。

```powershell
dotnet publish MSpecpp.Desktop -c Release -r win-x64 --self-contained true -o publish
```

打包后运行 `publish/MSpecpp.Desktop.exe`。
