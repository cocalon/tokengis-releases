# TokenGIS 1.1.0

首个公开发布版。

## 新增：拍照式立面成像

倾斜摄影场景可以直接「拍房子」：

```python
from tokengis.osgb import OsgbScene

scene = OsgbScene(r"G:\你的\OSGB 目录")
shots = scene.photograph_edges(
    outline=outline,          # 单体化图斑（局部坐标），末点重复可省
    out="D:/shots/bldg01",
    z_base=19.5,              # 地面高程
    z_top=44.7,               # 屋顶高程
    px_per_m=30,              # 0.033 m/px
)
# → top.png + edge_01.png … edge_NN.png（按图斑顶点顺序编号）
# → 控制台打印每条边的罗盘朝向（N/NE/E/…）
```

- **自动计算**相机、法线、裁剪平面、像素尺寸，无需手算几何
- **默认遮挡剔除**：`clip_offset=2.0` 保住招牌 / 雨棚 / 空调架，`clip_depth=12.0` 挡住穿透后看到的对面楼
- 另有 `photograph()` 拍「顶面 + 外接矩形四个立面」
- 新增 `BuildingSnapshot` 类型（路径 / 尺寸 / 相机 / 裁剪平面）

## 新增：云服务器与容器授权

云主机没有显卡、磁盘序列号、内存条序列号，这三项天然采不到。1.1.0 改用**云自身的标识填充**，写码格式与匹配权重完全不变：

| 组件 | 云上来源 |
|---|---|
| `system_uuid` | `SOUTHGIS_INSTANCE_ID`（云实例 ID）→ `product_uuid` → `machine-id` |
| `memory` | `/proc/meminfo` 的 `MemTotal` |
| 显卡槽位 | `云厂商|实例规格`（如 `Alibaba Cloud|ecs.g6.large`） |
| 磁盘槽位 | `cloud-disk|<实例ID>` |

⇒ 容器重建后**不需要重新授权**（绑定的是云实例 ID，不是容器 MAC）。

## 新增：授权可观测性

```python
from tokengis import license
license.activation_state()
# {'state': 'pending', 'machine_code': 'SG1-…', 'server': '…', 'failures': 1, 'hint': '…'}
```

七种状态：`approved` / `pending` / `network_error` / `offline_mode` /
`fingerprint_incomplete` / `license_unwritable` / `not_requested`。

报错文案明确为「**自动提交 + 管理员放行**」两步，并按平台给出对应指引。

## 其他

- **多级 LOD 分层渲染**（L15→L21→叶），缓解立面缺块
- `render_many()` 批量渲染、`z_range()` 高程范围查询
- `clip` 裁剪平面（三角形级剔除）
- 渲染性能：60×60 m 正交由 12.74 s 降至 **0.39 s**；全场景与单瓦片耗时比 **0.96**

## 下载

| 平台 | 文件 |
|---|---|
| **Windows x64** | `tokengis-1.1.0-cp311-abi3-win_amd64.whl` |
| **macOS arm64** | `tokengis-1.1.0-cp311-abi3-macosx_11_0_arm64.whl` |
| **Linux x86_64** | `tokengis-1.1.0-cp311-abi3-manylinux_2_28_x86_64.whl` |
| **Linux aarch64** | `tokengis-1.1.0-cp311-abi3-manylinux_2_28_aarch64.whl` |

四个包都是 `cp311-abi3`，Python 3.11/3.12/3.13 通用。Linux 基准 glibc 2.28。

```bash
pip install tokengis-1.1.0-cp311-abi3-win_amd64.whl
```

## ⚠️ 安装不等于授权

首次调用需要授权的接口时，机器码会自动提交到授权服务器，但**需要管理员在后台放行**。用
`license.activation_state()` 查看进度；`state` 为 `pending` 时把 `machine_code` 发给授权管理员即可。

云服务器 / 容器请设置：

```bash
SOUTHGIS_LICENSE_PATH=/data/license/tokengis.license   # 持久可写卷
SOUTHGIS_INSTANCE_ID=i-bp1xxxxxxxx                     # 云实例 ID
```
