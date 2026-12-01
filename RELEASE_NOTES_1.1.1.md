# TokenGIS 1.1.1

修正对外地址，功能与 1.1.0 完全相同。

## 修正

之前错误提示里写的「更新服务 / 安装与技术问题见 `gis.k16.cn`」，正确地址是 **`www.tokengis.com`**。

| 位置 | 修正 |
|---|---|
| `tokengis/license.py` 报错文案 | `gis.k16.cn` → `www.tokengis.com` |
| native 扩展（`.so` / `.pyd`）内的报错文案 | 同上 |
| 构建文档、发布页 | 同上 |

授权服务地址 `lic.tokengis.com` 不变。

> 如果你已经装了 1.1.0，功能上没有任何差别，只在这一句提示文案上不同；
> 不重装也不影响使用。

## 下载

| 平台 | 文件 | 大小 |
|---|---|---|
| **Windows x64** | `tokengis-1.1.1-cp311-abi3-win_amd64.whl` | 17.5 MB |
| **macOS arm64** | `tokengis-1.1.1-cp311-abi3-macosx_11_0_arm64.whl` | 14.8 MB |
| **Linux x86_64** | `tokengis-1.1.1-cp311-abi3-manylinux_2_28_x86_64.whl` | 16.2 MB |
| **Linux aarch64** | `tokengis-1.1.1-cp311-abi3-manylinux_2_28_aarch64.whl` | 15.2 MB |

```bash
pip install tokengis-1.1.1-cp311-abi3-manylinux_2_28_x86_64.whl
```

`cp311-abi3` ⇒ Python 3.11 / 3.12 / 3.13 通用。Linux 基准 glibc 2.28。

## ⚠️ 安装不等于授权

首次调用需要授权的接口时，机器码会自动提交到 `lic.tokengis.com`，但**需要管理员在后台放行**。

```python
from tokengis import license
license.activation_state()      # state / machine_code / hint
```

云服务器 / 容器请设置：

```bash
SOUTHGIS_LICENSE_PATH=/data/license/tokengis.license   # 持久可写卷
SOUTHGIS_INSTANCE_ID=i-bp1xxxxxxxx                     # 云实例 ID（重建容器不失效）
```

## 1.1.0 的内容（本版继承）

- **拍照式立面成像**：`OsgbScene.photograph()` / `photograph_edges()`（顶面 + 每条边，编号 `top` / `edge_01…`）
- **云服务器与容器授权**：用云实例 ID / 云厂商规格填充采不到的指纹段
- **授权可观测性**：`license.activation_state()`，七种状态可判
- 多级 LOD 分层渲染、`clip` 裁剪平面、`render_many`、`z_range`
- 渲染性能：60×60 m 正交 12.74 s → 0.39 s
