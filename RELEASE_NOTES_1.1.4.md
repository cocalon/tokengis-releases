# TokenGIS 1.1.4

新增 **3D Tiles（倾斜摄影瓦片集）** 支持，并累积了 1.1.3 与 1.1.4 的矢量叠加、相交、裁剪改进。

## 新增：3D Tiles 支持

3D Tiles 场景现在可以直接读取、渲染、拍照、算土方，与 OSGB 用同一套接口：

```python
import tokengis
from tokengis import threedtiles

scene = tokengis.open_scene("D:/data/3dtiles/tileset.json", crs="EPSG:32650")
scene.render_png("top.png", 800, 800, camera=camera, mode="texture")
scene.photograph(outline, "shots/bldg01", z_base=21.2, z_top=41.2)
```

- **读取**：`Tiles3DScene`、`threedtiles.tiles3d_info`；`open_scene()` 自动识别 `tileset.json`（GLB / b3dm），支持瓦片与节点 transform 链、glTF Y-up → Z-up、内嵌 / 外部 / data URI 贴图与 `baseColorFactor` 纯色兜底，ECEF 经 CRS 转为投影坐标。
- **渲染与拍照**：与 OSGB 共用 `render_png` / `render_many` / `photograph` / `photograph_edges` 与 `BuildingSnapshot`（同一份 `RenderSceneMixin`）。
- **土方**：`threedtiles.earthwork_volume`（瓦片集）与 `mesh_earthwork_volume`（任意三角网）计算相对设计标高的挖方、填方与面积。
- **性能**：贴图按批惰性解码、画完即释放，并按可见窗口 / 裁剪平面粗剔除（只跳过解码，不改像素；`TOKENGIS_OSGB_NO_CULL=1` 可关闭对照）。真实数据（418 叶瓦片 / 44.3 万顶点 / 159 MB）拍 60×40 m 目标：`photograph` 19.3 s → 0.51 s，`photograph_edges` 18.7 s → 0.92 s；剔除前后 5 个视角逐字节一致。

## 修复：俯视带方位角的正交相机可见窗口

相机 `up` 带方位角时（旋转俯视），真实可见范围是旋转矩形；旧实现按轴对齐窗口（±半幅）剔除瓦片，会把四角处真正可见的瓦片误剔除导致漏画。现按相机基向量取屏幕四角的外接矩形，`up = (0, 1, 0)` 时结果与旧版逐位相同。OSGB 与 3D Tiles 同时生效。

## 矢量叠加 / 相交 / 裁剪改进

- **Clip / Erase 共用工作网格**：掩膜融合与随后的裁剪或擦除共用同一工作网格，避免同一条边被舍入到不同位置（样本 Erase 输出由 287、355 行降至 37、33 行）。
- **Union**：修正 `GAPS` / `NO_GAPS` 参数映射；双图层等覆盖边界保留来源边界，来源归属优先使用面内采样点。
- **Intersect**：显式固定工作网格（`grid_size` / `grid_origin`）接入；容差图边索引改为中位数分组，约 40 万顶点用例 6.26 s → 4.26 s，输出逐字节一致。
- **几何**：窄多边形环保持正确方向（winding）。

## 1.1.3 的内容（本版继承）

`union` / `erase` 内存与耗时优化：默认 union 不再单独构建 gaps 全层 dissolve 图、属性在原生侧内部直传、减少结果几何克隆；26.7 万面实测 union 13.25 s / 峰值 4,409 MiB（上一版 16.77 s / 5,337 MiB），erase 4.13 s / 3,501 MiB（上一版 4.97 s / 3,739 MiB）。

## 下载

| 平台 | 文件 |
|---|---|
| **Windows x64** | `tokengis-1.1.4-cp311-abi3-win_amd64.whl` |
| **macOS arm64** | `tokengis-1.1.4-cp311-abi3-macosx_11_0_arm64.whl` |
| **Linux x86_64**（glibc 2.28+） | `tokengis-1.1.4-cp311-abi3-manylinux_2_28_x86_64.whl` |
| **Linux aarch64**（飞腾/鲲鹏） | `tokengis-1.1.4-cp311-abi3-manylinux_2_28_aarch64.whl` |

```bash
pip install tokengis-1.1.4-cp311-abi3-manylinux_2_28_x86_64.whl
```

`cp311-abi3` ⇒ Python 3.11 / 3.12 / 3.13 通用。mac 版与 Linux 版不含 viewer；MDB 只读（写请用 GeoPackage / FileGDB / Shapefile）。

## 提醒

安装不等于授权。`license.activation_state()` 可查看激活进度；`state` 为 `pending` 时把 `machine_code` 发给授权管理员放行即可。
