# TokenGIS 算子库 · 发布页

TokenGIS 是纯自研的 GIS 算子库（Python），覆盖**数据读写、空间分析、栅格与点云、倾斜摄影成像**等约 1500 个公开接口，不依赖任何第三方 GIS 运行时。

本仓库**只放发布产物**（wheel），源码与构建流水线在私有仓库中维护。

---

## 下载

| 平台 | 文件 | 大小 |
|---|---|---|
| **Windows x64** | `tokengis-1.1.2-cp311-abi3-win_amd64.whl` | 17.5 MB |
| **macOS arm64**（Apple Silicon） | `tokengis-1.1.2-cp311-abi3-macosx_11_0_arm64.whl` | 14.8 MB |
| **Linux x86_64** | `tokengis-1.1.2-cp311-abi3-manylinux_2_28_x86_64.whl` | 16.2 MB |
| **Linux aarch64**（飞腾/鲲鹏） | `tokengis-1.1.2-cp311-abi3-manylinux_2_28_aarch64.whl` | 15.2 MB |

Python 3.11 / 3.12 / 3.13 通用（`cp311-abi3`）。Linux 包基准 glibc 2.28
⇒ 覆盖麒麟 V10 SP1+ / 统信 UOS 20 / Ubuntu 20.04+ / CentOS 8+。

所有 wheel 都是 **`cp311-abi3`** —— 一个文件同时支持 Python 3.11、3.12、3.13，升级小版本不必重装。

下载入口：[Releases](../../releases)

---

## 安装

```bash
pip install tokengis-1.1.2-cp311-abi3-win_amd64.whl
```

验证：

```python
import tokengis
print(tokengis.__version__)          # 1.1.2
from tokengis import crs
print(crs.to_wkt('EPSG:2363')[:40])
```

---

## ⚠️ 下载不等于授权

本库需要授权才能执行真实算子。**装完不会立刻可用**，授权是两步：

```
① 请求自动提交 —— 首次调用需要授权的接口时，机器码自动 POST 到授权服务器
② 管理员放行 —— 需要授权管理员在后台把这台机器放行
```

自查进度：

```python
from tokengis import license
state = license.activation_state()
print(state['state'])         # pending / approved / network_error / ...
print(state['machine_code'])  # 把这串发给授权管理员
```

| `state` | 含义 | 处理 |
|---|---|---|
| `approved` | 已有可用授权 | 无需处理 |
| `pending` | 请求已送达，等管理员放行 | 把 `machine_code` 发给管理员 |
| `network_error` | 连不上授权服务器 | 检查代理 / 出网策略 |
| `offline_mode` | 未配置激活服务器 | 用离线授权 `license.install_license()` |
| `fingerprint_incomplete` | 硬件指纹不足（本地问题） | 见下方「云服务器」 |
| `license_unwritable` | 授权目录不可写 | 设 `SOUTHGIS_LICENSE_PATH` 到持久卷 |

**云服务器 / 容器**：需要设置两个环境变量

```bash
SOUTHGIS_LICENSE_PATH=/data/license/tokengis.license   # 持久可写卷
SOUTHGIS_INSTANCE_ID=i-bp1xxxxxxxx                     # 云实例 ID（重建容器不失效）
```

---

## 环境要求

| 项 | 要求 |
|---|---|
| Python | 3.11 / 3.12 / 3.13 |
| Windows | x64 |
| Linux | glibc ≥ 2.28（麒麟 V10 SP1+ / UOS 20 / Ubuntu 20.04+ / CentOS 8+） |
| 系统依赖（Linux） | `libodbc2`、`libgomp1`、`libgl1`、`libglib2.0-0` |

> MDB（Access）在 Linux 上是**只读**；需要写入请使用 GeoPackage / FileGDB / Shapefile。

---

## 在线文档

- **API 参考**（约 1000 个接口，按领域分组，可搜索）：<https://cocalon.github.io/tokengis-releases/api-reference.html>

---

## 支持

- 产品 / 下载 / 更新服务：<https://www.tokengis.com>
- 授权服务：<https://lic.tokengis.com>

---

_本仓库仅包含发布产物，不接受 Pull Request。_
