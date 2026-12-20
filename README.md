# tinyshare / minishare 安装备份

本仓库提供 **tinyshare** 与 **minishare** 两个金融数据包的 wheel 安装包与安装说明。

两个包都是 Tushare 数据的轻量封装（字节码保护、需授权码），**均已从 PyPI 下架**：
`pypi.org`、阿里云、清华、中科大等公开镜像全部返回 404，导致 `pip install tinyshare` 直接失效。
本仓库保存可用的 wheel，并整理出当前仍然有效的官方源站，便于他人重新安装。

---

## 两个包对照

| | tinyshare | minishare |
|---|---|---|
| 本仓库版本 | 0.1028.0 | 0.1009.0 |
| wheel 大小 | 268,650 字节 | 114,014 字节 |
| sha256 | `9708a6467507679697f551a884fe9b2c4fa41b405ed7cb49e7af926d681721cc` | `e3f199bc735e6e44ad11a7fc054405ab6118adb75291d65ff6691a6141098206` |
| 官方源站最新版 | 0.1040.0 | 0.1009.0 |
| 许可 | MIT（wheel 内含 LICENSE） | MIT（METADATA 声明，wheel 内无 LICENSE 文件） |

---

## 安装方式

### 方式一：官方源站（推荐，可拿到最新版）

两个包共用同一个官方私有源 `https://minidoc.pages.dev/simple/`：

```bash
pip install -U tinyshare  --extra-index-url https://minidoc.pages.dev/simple/
pip install -U minishare --extra-index-url https://minidoc.pages.dev/simple/
```

指定版本：

```bash
pip install -U "tinyshare==0.1040.0"  --extra-index-url https://minidoc.pages.dev/simple/
pip install -U "minishare==0.1009.0" --extra-index-url https://minidoc.pages.dev/simple/
```

macOS 系统自带 Python 的用法（本项目生产环境）：

```bash
PYTHONHOME="" /usr/bin/python3 -m pip install --user -U tinyshare minishare \
  --extra-index-url https://minidoc.pages.dev/simple/
```

### 方式二：直接安装本仓库的 wheel（离线 / 官方源不可用时的兜底）

```bash
pip install "https://github.com/zhiyzheng/tinyshare/raw/main/dist/tinyshare-0.1028.0-py3-none-any.whl"
pip install "https://github.com/zhiyzheng/tinyshare/raw/main/dist/minishare-0.1009.0-py3-none-any.whl"
```

也可以先下载再安装：

```bash
curl -LO https://github.com/zhiyzheng/tinyshare/raw/main/dist/tinyshare-0.1028.0-py3-none-any.whl
curl -LO https://github.com/zhiyzheng/tinyshare/raw/main/dist/minishare-0.1009.0-py3-none-any.whl
pip install tinyshare-0.1028.0-py3-none-any.whl minishare-0.1009.0-py3-none-any.whl
```

### 方式三：腾讯云 PyPI 镜像（仅 tinyshare，含全历史版本）

腾讯云镜像完整保留了 tinyshare 的 **0.1001.0 ~ 0.1030.0** 全部历史版本：

```bash
pip install -i https://mirrors.cloud.tencent.com/pypi/simple/ tinyshare==0.1028.0
```

> 注意：该镜像的 minishare 只到 0.1006.0，**不含**上面用到的 0.1009.0，minishare 请走方式一或方式二。

---

## 这个包可靠吗

本仓库的两个 wheel 都做过三重校验：

| 校验项 | tinyshare 0.1028.0 | minishare 0.1009.0 |
|---|---|---|
| sha256 记录 | ✅ | ✅ |
| 与生产在用版本逐文件比对 | 64 文件**逐字节一致** | 57 文件**逐字节一致** |
| 干净目录安装 + 实盘取数 | 通过（个股日线） | 通过（实时行情） |

tinyshare 的 wheel 取自腾讯云 PyPI 镜像，minishare 的 wheel 取自官方源站，均为原始发布产物，未作任何修改。

---

## 依赖

两个包都依赖 `tushare` 与 `pandas`：

```bash
pip install tushare pandas
```

---

## 支持的 Python 版本

两个 wheel 都内置了多套字节码，目录为 `py38` / `py39` / `py310` / `py311` / `py312` / `py313` / `py314`。

**必须使用上述版本之一的 Python**，否则会因字节码不兼容而报错——包内不含 `.py` 源码，无法现场编译。例如 Python 3.15 就没有对应目录，无法运行。

---

## 使用

**tinyshare**（Tushare 风格接口）：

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

**minishare**（实时行情，支持通配符批量查询）：

```python
import minishare as ms

df = ms.pro_api('你的授权码').rt_k_ms(
    ts_code='6*.SH,000001.SZ',
    extFields='date'
)
print(df)
```

**授权码需自行向对应提供方申请，本仓库不包含、也无法提供授权码。**
装上包只是第一步，没有有效授权码仍然无法取数。

---

## 许可

两个包均为 MIT License，版权分别归 TinyShare 与 MiniShare 所有（见 [LICENSE](LICENSE)，取自 tinyshare wheel 内置的原始许可文件）。

## 免责说明

本仓库仅为「原发布渠道失效后的安装备份」，不作任何修改，版权归原作者所有。
若原作者要求移除，将立即删除本仓库。
