# 招募候选刷新 / Recruitment Refresh

**9.0.6 适配候选 0.3.5** 已构建并通过离线测试。普通候选清理适配与商队技能初始化路线已对照 Steam 暂存的新版 EXE 校验，待 9.0.6 安装后的实机验收。 [候选验收记录](docs/acceptance-results-0.3.5.json)

**0.3.4 已公开发布至[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)。** 修复巴什瓦商队刷新后招募页未恢复的问题；199 项离线测试通过，直接补验爪语者三系、巴什瓦运输将领、四种灾祸领主、迁都兼容及实际操作后的存读档。上传回执、公开正文、更新日志、依赖、封面及原图库核对通过。账号随后显示另一台机器正在运行《十字军之王 III》，本机 Steam 保持普通客户端主动离线，真实订阅下载、远端启动器元数据及订阅包前端载入检查等待账号空闲后补验，尚未计为通过。见[第二批 DLC 报告](docs/dlc-compatibility-20261118-round2.md)及[发布回执与待验项](docs/workshop-publication-0.3.4.json)。以下为早期版本的历史记录。

**0.3.3 已公开发布至[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)。** 修复混矮独立运输将领列表缺少刷新入口，以及多法术系领主刷新后返回默认法术系的问题。197 项离线测试通过；精确最终包完成混矮闲置／在途保护、背景重抽、正常雇用与护卫核对、死亡系领主 2→3 后保持死亡系及正常雇用，并与迁都 0.2.0 共同验收。公开正文、更新日志、启动器元数据、封面与原图库核对通过，真实订阅包与已验收包哈希相同，订阅包的离线前端载入身份核对通过；测试装载已清理，Steam 已恢复普通客户端主动离线。见[本轮 DLC 报告与范围](docs/dlc-compatibility-20261118.md)及[发布回执](docs/workshop-publication-0.3.3.json)。巴什瓦仍未拥有，爪语者与巴什瓦运输将领未直接补测。

以下为已发布版本的历史记录；0.3.2 发布时混矮尚无本机授权，现已完成上面的补验。

**0.3.2 已公开发布至[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)**。商队保留原领队、姓名和名额，只重抽背景；有随机背景的有限来源池保持人数及附加特性点数，有培养进度时拒绝刷新。192 项离线测试通过；最终包通过震旦连续两次 1→1、正常雇用及护卫队兵种核对，史兰 1→1、特性点数／默认技能保留及正常雇用。公开正文、更新日志、启动器元数据、封面、原图库及真实订阅包哈希核对通过；订阅下载包的前端载入身份检查通过，测试装载已清理，Steam 已恢复主动离线。**混矮、巴什瓦商队无本机授权，未直接实测；其余有限池未逐类型实测，联机未实机验收。冰雪宫廷训练结果重抽仍不支持，固定专属人物继续保护。** 见[实现与实机记录](docs/special-recruitment-implementation-0.3.2.json)及[发布回执](docs/workshop-publication-0.3.2.json)。

此前 **0.3.1 已公开发布**至[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)：修复多法术系目标识别、悬停选中态、开局履历漏记及刷新后的法术系/分类恢复。90 项共用、82 项专属离线测试通过；9.0.5 高精实测生命系 1→3、高等系 6→6、王子 4→4、保护人物保留、正常招募和按钮避让。**本机无巴什瓦角色包授权，爪语者未直接实测；经用户确认，以同机制实测并披露后发布。联机仍未实机验收。** 正文、更新日志、封面、原图库、启动器元数据及实际订阅包哈希核对通过，Steam 已恢复普通客户端主动离线。见[实机报告](docs/native-acceptance-0.3.1.md)、[精确包验收](docs/acceptance-results-0.3.1.json)与[发布回执](docs/workshop-publication-0.3.1.json)。

**0.3.0 已公开发布**，增加实验性多人同步；更新说明、公开正文、图库、启动器元数据和实际订阅包哈希均已核对。见[发布回执](docs/workshop-publication-0.3.0.json)。本次按用户要求仅做单机实机回归，联机只做离线模拟，不宣称已通过多人实测。见[同步协议与恢复限制](../../docs/multiplayer-transport.md)及[更新日志](CHANGELOG.md)。下文保留已发布版本历史。

最终 0.3.0 包已通过 9.0.5 基斯里夫单机回归（牧首 5→5、波耶 1→3、保护人物保留、正常招募、图标避让）；实测发现并修复事件字符串截断造成的 stale 误判。见[候选验收与失败诊断](docs/multiplayer-implementation.json)。

历史工坊版本 **0.2.4**：点击刷新时，选中的非空普通招募子类型不足 **3 名**就补足到 3 名，已有更多候选时不缩减。受保护候选保留，新增人物只沿用同类人物的性别，不复制其特性。原版招募费用、容量及解锁条件保持；空池与特殊招募不扩充。已通过 76 项共用、67 项专属测试及 9.0.5 离线实机的 1→3、2→3、5→5 和新增候选正常招募。工坊更新说明已公开，订阅下载包哈希一致，Steam 已恢复主动离线。见[更新日志](CHANGELOG.md)、[人数验收](docs/candidate-count-0.2.4.json)和[发布回执](docs/workshop-publication-0.2.4.json)。

此前候选 `0.2.3` 的修复已包含在 0.2.4，未单独发布：在 Windows x64、游戏 `9.0.5.0` / Steam build `26403568` 离线实机通过波耶与牧首刷新、受保护候选保留、刷新后的正常招募及图标避让。新增精确引擎构建校验，禁止商队/车队特殊类型进入普通刷新。原始反馈场景未完整复现，不宣称全种族兼容。见[9.0.5 验收](docs/compatibility-9.0.5.json)与[调查记录](docs/update-9.0.5-investigation.md)。

《全面战争：战锤 3》“招募候选刷新”Mod：普通领主/事务官招募刷新。本目录是[多 Mod 仓库](../../README.md)中的独立项目。

`0.2.2` 已发布至[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)：原生刷新图标、可见分类页识别修复及 3 张实机图片，图库和正文均已更新。73 项共用测试、55 项 Mod 测试及基斯里夫领主/牧首实机回归通过，订阅下载包哈希一致。实机范围为 100% UI 缩放、原生控件避让；不宣称其他 Mod 兼容。见[验收状态](docs/acceptance-results-0.2.2.json)和[发布回执](docs/workshop-publication-0.2.2.json)。以下为旧版本历史。

`0.2.1 Alpha` 已更新[原工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830548217)，正文、发布包、远端启动器元数据和真实订阅下载均已核对。旧启动器自身的原生读取接口已返回本 Mod；完整游戏内回归和截图按用户授权后补。见[发布记录](docs/workshop-publication.md)。

`0.2.1` 将按钮移到“招募”右侧，单击直接刷新，成功后返回招募页；保留错误提示、执行中防重和关闭面板保护。两个 Mod 的老启动器元数据均已补齐，订阅包哈希和旧启动器接口读取已验证；实际字体渲染与游戏行为仍待验，见[修复验收](docs/ui-launcher-fix-0.2.1.md)。

此版本不再包含迁都功能；迁都已拆为[独立 Mod](../move_capital/README.md)，已发布于[独立工坊条目](https://steamcommunity.com/sharedfiles/filedetails/?id=3830651933)。旧存档中已经迁移的首都保持现状，不会回滚。

原 0.1.0 合并版已完成离线真实按钮刷新、正常招募及各 10 次连续按钮操作通过；受伤、不朽、已招募和未知履历人物保护通过。类型由引擎的普通自动生成标记与实际候选职业共同识别，冰雪宫廷等特殊训练不启用。本机完整玩家流程实测为基斯里夫波耶老爷和牧首，另有帝国两类法师共用原生池的隔离实验；不据此宣称全种族兼容。见 [同类 Mod 调查与新实验](docs/similar-mods-research.md) 与 [验收报告](docs/acceptance-report.md)。

刷新功能需要启用 [memreader Plus](https://steamcommunity.com/sharedfiles/filedetails/?id=3811098873)。本项目通过它调用游戏自己的候选清理及商队技能初始化函数，不直接改写人物或容器内存。普通池适配识别 Windows x64、WH3 `9.0.4.0`／`9.0.5.0`；新商队及有限池适配仅支持已校验的 `9.0.5.0`，本轮实测为单人超凡帝国。缺少依赖或函数签名／结构校验失败时停止对应刷新。

在工坊订阅本 Mod 和 memreader Plus，并在启动器中同时启用。进入单人超凡帝国后，在人物招募页选择候选类别并点击“刷新候选”。普通及有限来源池继续保护旧存档中履历不明的候选；0.3.2 商队候选另由原版当前待雇用记录与原生未培养资格共同核实。

## 开发

以下命令从仓库根目录执行。构建只需要 Python 标准库：

```powershell
python tools/build.py --mod recruitment_refresh
python tools/build.py --mod recruitment_refresh --language en --output mods/recruitment_refresh/build/en
```

产物为本目录的 `build/xatw3_campaign_utilities.pack` 和含 SHA-256 的 `manifest.json`。包内文件来自 `src/`，本地化来自 `localisation/`，包名等配置见 [mod.json](mod.json)。构建不会改动游戏安装；英文构建为替代语言版本，不与中文包同时启用。

离线检查使用 Python 3.13 与 Lupa 提供的 Lua 5.1：

```powershell
py -3.13 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements-dev.txt
.venv/Scripts/python.exe tools/test.py --mod recruitment_refresh
```

根目录 `tools/live_probe.py --mod recruitment_refresh` 构建单独的引擎测试夹具；只在专用测试环境显式安装，正式包不会包含该夹具。它允许从指定本机目录执行可信测试命令，不能与正式包一起上传。专属离线用例在 `tests/`，封面绘制脚本在 `tools/preview.py`；共用入口见 [项目结构](../../docs/project-structure.md)。

## 文档

- [预研报告](docs/feasibility-study.md)
- [设计文档](docs/mod-design.md)
- [商队与其他特殊招募的支持范围分析](docs/special-recruitment-scope-20261116.md)
- [测试验收与发布方案](docs/test-acceptance-plan.md)

根目录发布工具 `tools/workshop.py --mod recruitment_refresh` 默认要求本目录验收清单的 `mod_id`、包名、哈希一致且 L0–L3 全部 PASS。本次用户明确要求 0.2.1 先发布，显式使用[新包专用延期记录](docs/publication-waiver-0.2.1-20261031.json)仅延期该包的 L2/L3，原始待验状态保留。工坊资料和既有条目状态在 `workshop/`；工具更新同一个条目，上传回执与公开查询验证分别记录。
