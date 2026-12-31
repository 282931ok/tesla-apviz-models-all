# 自车模型订阅仓库（合并版）

供 MCU2-Model-Manager（车辆模型）订阅的自车模型合集，合并自：

- pjaxcn/tesla-apviz-models：Cybertruck、AE86、Harrier GR7、Roadster 2、Roadster 2 HD（Model 3）
- torobucks/tesla-apviz-models-modely：F1 RB22、F1 SF-26（老款 Model Y，`Ego/Y/Model_Y_High.tscn`）

| id | 名称 | 车型 | 版本 |
|---|---|---|---|
| cybertruck | Cybertruck 金属A档 | MODEL_3 | 1.3 |
| ae86 | Toyota AE86 Trueno (Initial D) | MODEL_3 | 1.5 |
| harrier-gr7 | Harrier GR7 鹞式战斗机 | MODEL_3 | 1.7 |
| roadster2 | Roadster 2 白色（参考图重制版） | MODEL_3 | 5.1 |
| roadster2hd | Roadster 2 白色 高清 | MODEL_3 | 1.0 |
| rb22y | F1 RB22 (Model Y) | MODEL_Y | 1.3 |
| sf26y | F1 SF-26 (Model Y) | MODEL_Y | 1.1 |
| cybertruck-y | Cybertruck（Model Y 版） | MODEL_Y | 1.0 |
| ae86-y | Toyota AE86 Trueno（Model Y 版） | MODEL_Y | 1.0 |
| harrier-gr7-y | Harrier GR7 鹞式（Model Y 版） | MODEL_Y | 1.0 |
| roadster2-y | Roadster 2 白色（Model Y 版） | MODEL_Y | 1.0 |
| roadster2hd-y | Roadster 2 白色 高清（Model Y 版） | MODEL_Y | 1.0 |

订阅地址：`https://github.com/<owner>/<repo>`（GitLab 同样支持）。

### Model Y 重制版（`*-y`）

pjaxcn 的 5 款都是 Model 3 场景（`Ego/3/Model_3.tscn`），直接换文件名丢进 `Ego/Y/` 会让 apviz 崩进重启循环。
`*-y` 这 5 款走的是「保留原厂骨架、只换网格」：

- 场景仍用原厂 `Ego/Y/Model_Y_High.tscn`，整棵节点树（灯光接线、轮毂、门轴 Spatial、镜头位）原样不动；
- 只把车身、四门、前机盖/尾门、前后灯组、转向/刹车/倒车灯、充电口、车窗、后视镜引用的 Y 原生网格换成模型自带的 `ArrayMesh .tres`；
- 被替换节点上的 `material/0..N` 覆盖已删除，车漆用模型自带材质；
- 轮毂与灯光信号沿用原厂 Y（不追求轮毂、灯光造型适配），未上车验证。


## 快速开始：从别的订阅仓库收录模型

```sh
# 直接从 GitHub 仓库（默认 main 分支，可加 @branch）下载并收录所有新模型
python tools/merge_repo.py . https://github.com/Zhangtaiy/tesla-apviz-models-ty

# 只收录指定 id；已存在的 id 用 --bump 替换并升版本（patch/minor/major）
python tools/merge_repo.py . https://github.com/用户/仓库 --ids roadster,rb22 --bump patch

# 也可以先用 --dry-run 看会收录哪些模型
python tools/merge_repo.py . https://github.com/用户/仓库 --dry-run
```

## 快速开始：从成品包转换

需要准备：**原厂包**（从车机复制的 `/usr/tesla/UI/assets/ap_visualization.zip`，仅本地使用，不要提交）和**成品包**。成品包支持三种形态：

- 完整的 `ap_visualization.zip`（原厂文件 + 模型已合并，Godot 3.2.2 格式）；
- 增量 zip / 目录（只含 `Ego/`、`.import/` 下的新增或替换文件）；
- 与 `ap_visualization.zip` 同布局的目录。

步骤如下（在仓库根目录执行）：

```sh
# 1) 把模型条目写进 apviz.json（id 只含小写字母和数字，发布后不再改）
#    原厂包 SHA-256 用 certutil -hashfile <原厂包> SHA256（Windows）或 sha256sum <原厂包> 得到
python tools/new_model.py mycar "我的车" --car MODEL_3 --base <原厂包sha256>

# 2) 提取并校验（BASE 指向你车上的原厂包；--preview 可选，把 spin_*.jpg / shot_*.jpg 一并复制）
#    Windows PowerShell: $env:BASE = "D:\path\ap_visualization.zip"
#    bash:               export BASE="/path/ap_visualization.zip"
python tools/import_model.py . mycar D:\path\roadster_pack.zip --preview D:\path\preview

# 3) （可选）补齐缺失的预览图后再回填清单
python tools/pack.py .

# 4) 校验清单是最新的
python tools/pack.py --check .
```

`import_model.py` 会拒绝：成品包缺少原厂文件（完整包）、改动 `Ego/` 与 `.import/` 之外的文件、增量包没有替换任何原厂文件等情况。
预览图不会自动渲染（需要 Godot 3.2.2 + Xvfb，见 `docs/format.md`），没有预览图也能正常下载切换，但车机上的 360° 预览会为空。

之后 `git add -A && git commit && git push` 到公开的 GitHub / GitLab 仓库即可。
在车机应用里打开「车辆模型 → 订阅 → 添加仓库」，填入 `https://github.com/<你>/<仓库>`（末尾可加 `@分支或标签`），
信任并添加后在「模型」页下载，驻车（P 挡）点「使用」切换。

> 不想用本仓库工具时，也可以直接复制上游 [`DooperJ/tesla-apviz-models`](https://github.com/DooperJ/tesla-apviz-models)
> 的格式与 `tools/`，本仓库的 `apviz.json` 与它完全兼容。

## `apviz.json` 中手写的字段

```json
{
 "id": "mycar",
 "name": "我的车",
 "version": "1.0",
 "author": "你的名字",
 "description": "两句话以内：是什么车，有哪些动作。",
 "changes": "这一版改了什么，一句话。",
 "requires": {
  "cars": ["MODEL_3"],
  "base_sha256": ["<原厂包 sha256>"]
 },
 "root": "models/mycar/resources",
 "pictures": "models/mycar/preview",
 "shot_titles": {"shot_flaps": "前后翼"}
}
```

- `base_sha256`：在哪些原厂包上测试过。不在列表里时应用会标「当前系统版本未测试」并在切换前提醒。
- `files`、`needs`、`preview`、`download_size` 由 `tools/pack.py` 自动填写，**不要手改**。
- `needs` 是模型引用但没有自带的原厂文件；原厂包缺任何一个、或模型没有替换任何原厂文件时，应用不允许使用。
- 内容变了必须升版本（`1.0` → `1.1`），已发布版本不要改内容。
- 同一时间只用一款模型，各模型在包内可复用相同路径（如 `Ego/F1/`），不会冲突。
- 只放 `Ego/` 和 `.import/` 下的文件；下载任意模型都会拉整个仓库，图片与文件不宜过多。

## 已验证的原厂包

Model 3 MCU2 原厂 `ap_visualization.zip` 的 SHA-256（可在 `new_model.py --base` 中直接使用）：

| 固件 | SHA-256 |
|---|---|
| `2026.26.200.11` | `de19bdb307f9d75a5684745602d7da0356d2a789592e6d827d0462460f74bcce` |
| `2025.45.32.1` | `a2581d407ed84973323ecd858d4871c890270b5e29cbd456a4a6959a6d94d6f7` |

老款 Model Y（Intel MCU2）原厂 `ap_visualization.zip`：

| 固件 | SHA-256 |
|---|---|
| `2025.05.1` | `6cfa2488b7623febdf1d143885464441f5b6ad0281aea5859dc91ca53ee4e55d` |

其他固件请在 `apviz.json` 里换成自己车上的包哈希；手动安装或调试前务必备份原厂包。

## 已有的社区模型仓库

| 仓库 | 内容 | 适用 |
|---|---|---|
| [DooperJ/tesla-apviz-models](https://github.com/DooperJ/tesla-apviz-models) | F1 RB22（v1.3）、F1 SF-26（v1.1） | Model 3 MCU2（MODEL_3） |
| [rapRabbit/tesla-apviz-models-y](https://github.com/rapRabbit/tesla-apviz-models-y) | F1 RB22、SF-26 焕新 Y 适配（`Ego/Bayberry/Bayberry.tscn`） | 焕新 Model Y（MODEL_Y） |
| [daaaxie758-sys/tesla-apviz-models](https://github.com/daaaxie758-sys/tesla-apviz-models) | F1 RB22 老款 Y 适配（`Ego/Y/Model_Y_High.tscn`） | 老款 Model Y（MODEL_Y） |
| [Zhangtaiy/tesla-apviz-models-ty](https://github.com/Zhangtaiy/tesla-apviz-models-ty) | Cybertruck、AE86、Harrier（未上车验证） | Model 3 MCU2，需自行确认 |

## 风险提示

- 修改车机可视化资源存在风险：务必在 **P 挡** 操作，应用使用 `mount --bind` 无损覆盖，重启车机即恢复原厂。
- 模型包只允许替换 `Ego/` 与 `.import/` 下的文件，但 Godot 场景可携带脚本，请只订阅你信任的仓库。
- 本项目与 Tesla, Inc. 及各汽车 / 赛事品牌无任何官方关联，模型素材请自行确认授权。
