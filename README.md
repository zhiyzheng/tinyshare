# tinyshare 安装备份

本仓库提供 **tinyshare 0.1028.0** 的 wheel 安装包与安装说明。

tinyshare 是一个 Tushare 数据的轻量封装（字节码保护、需授权码），**现已从 PyPI 下架**：
`pypi.org`、阿里云、清华、中科大等镜像均返回 404，导致 `pip install tinyshare` 无法再使用。
本仓库保存一份 0.1028.0 的完整 wheel，便于他人重新安装。

---

## 这个包可靠吗

已做过三重校验：

| 校验项 | 结果 |
|---|---|
| 文件 sha256 | `9708a6467507679697f551a884fe9b2c4fa41b405ed7cb49e7af926d681721cc` |
| 与生产在用版本对比 | 64 个文件**逐字节完全一致** |
| 干净目录安装 + 实盘取数 | 通过（`pro.daily(ts_code='600519.SH', ...)` 正常返回数据） |

wheel 来源：腾讯云 PyPI 镜像（`mirrors.cloud.tencent.com`），该镜像完整保留了 tinyshare 的历史版本。

---

## 安装

### 方式一：直接安装本仓库的 wheel（推荐）

```bash
pip install "https://github.com/zhiyzheng/tinyshare/raw/main/dist/tinyshare-0.1028.0-py3-none-any.whl"
```

也可以先下载再安装：

```bash
curl -LO https://github.com/zhiyzheng/tinyshare/raw/main/dist/tinyshare-0.1028.0-py3-none-any.whl
pip install tinyshare-0.1028.0-py3-none-any.whl
```

macOS 系统自带 Python 的用法（对应本项目生产环境）：

```bash
PYTHONHOME="" /usr/bin/python3 -m pip install --user tinyshare-0.1028.0-py3-none-any.whl
```

### 方式二：上游镜像仍在，可指定版本安装

```bash
pip install -i https://mirrors.cloud.tencent.com/pypi/simple/ tinyshare==0.1028.0
```

该镜像同时保留其它历史版本（0.1001.0 ~ 0.1030.0），换版本号即可：

```bash
pip install -i https://mirrors.cloud.tencent.com/pypi/simple/ tinyshare==0.1030.0
```

---

## 依赖

tinyshare 自身依赖 `tushare>=1.2.0`，通常还需要 `pandas`：

```bash
pip install tushare pandas
```

---

## 支持的 Python 版本

wheel 内置了多套字节码，目录为 `py38` / `py39` / `py310` / `py311` / `py312` / `py313` / `py314`。

**必须使用上述版本之一的 Python**，否则会因字节码不兼容而报错（本包不含 `.py` 源码，无法现场编译）。例如 Python 3.15 就没有对应目录，无法运行。

---

## 使用

```python
import tinyshare as ts

ts.set_token('你的授权码')
pro = ts.pro_api()

df = pro.daily(
    ts_code='600519.SH',
    start_date='20261201',
    end_date='20261219'
)
print(df)
```

**授权码需自行向 tinyshare 提供方申请，本仓库不包含、也无法提供授权码。**
安装上包只是第一步，没有有效授权码仍然无法取数。

---

## 许可

MIT License，版权归 TinyShare（见 [LICENSE](LICENSE)，该文件取自 wheel 内置的原始许可）。

## 免责说明

本仓库仅为「原发布渠道失效后的安装备份」，不作任何修改，版权归原作者所有。
若原作者要求移除，将立即删除本仓库。
