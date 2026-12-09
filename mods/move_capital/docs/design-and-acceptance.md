# 独立迁都设计与最简验收

本 Mod 从原“征募与迁都”拆出，使用原版 `cm:change_home_region_of_faction`。支持 Windows x64、WH3 9.0.4、单人超凡帝国；目标须为玩家自有、非废墟、非围攻且不是当前首都的常规城镇。免费，不改变城市归属、等级或省会标记。

源码命名空间 `xatw3_move_capital`，UI/本地化前缀 `xatw3mc_`，消息通道 `xatw3mc`，保存键 `xatw3_move_capital_state`。不读取刷新 Mod 的状态，不导入其源码或原生辅助模块，不需要 memreader Plus。确认后先记录 EXECUTING，再执行并读回；结果不明时锁定，保存重载不自动重放。

离线检查有 37 项业务、4 项运行适配、3 项 UI、3 项真实入口解析，共 47 项；共用工具另有 42 项。覆盖取消、重复、过期、错误动作、所有权和围攻限制、建筑/省会保持、异常锁定、新通道实际分发、独立存档键及无原生依赖。正式包 15,128 字节，SHA-256 `ec85a9689efe42d4e0435157a952fd1a5fe8247d7743878f18195669064399c4`。

按用户要求，只进行单独启用的最简实机验收：仅加载本 Mod，既不启用刷新 Mod，也不安装或启用 memreader Plus。使用独立保存，选中自有的非首都城镇，点击迁都并确认；读回派系首都，核对城市归属、等级、省会标记保持。不做同时启用、压力或跨种族完整回归。

2026-10-31 独立实机最简验收通过：仅加载冻结正式包与独立测试分发器，未安装或启用刷新 Mod、memreader Plus。点击城镇原生迁都按钮并确认后，首都从 Zavastra 变为 Kislev；城市归属、等级、省会标记保持，独立动作序号为 1，旧刷新存档序号仍为 57。测试没有热重载生产代码，正式包也没有嵌入测试包。测试存档已清理，原偏好已按哈希恢复。

L0–L3 在本次最简范围内通过；未进行同时启用、存档重载、结束回合或完整压力回归。实际回执和文件哈希见 [机器可读摘要](acceptance-results.json)。2026-10-31 已发布为[工坊条目 3830651933](https://steamcommunity.com/sharedfiles/filedetails/?id=3830651933)，L4 公开页面、标题、BBCode、封面、无前置依赖、日志及下载包哈希核验通过。按用户最新优先级，功能截图在发布后补传。发布前均取得新鲜账号空闲证据，完成后已恢复 Steam 主动离线；见 [发布记录](workshop-publication.md)。

## 9.0.6 兼容性复查（2026-12-10）

迁都已通过原版 `cm:change_home_region_of_faction` 实现。兼容风险主要在按钮依赖城镇面板及原版对话框。若后续面板改版，可保留同一目标、确认和执行流程，改由独立战役控件触发。该路线还需验证目标同步与快捷键或控件冲突。 [原版脚本文档](https://chadvandy.github.io/tw_modding_resources/WH3/campaign/episodic_scripting.html#function:episodic_scripting:change_home_region_of_faction)

工坊的 Change Faction Capital 和 Capital Relocation 也把入口放在重命名按钮旁，同时为首都增加 20% 建筑收入。前者允许切换 AI 派系首都，后者允许切换附庸首都。作者说明未提供 9.0.6 下兼容性更好的验证证据。 [Change Faction Capital](https://steamcommunity.com/sharedfiles/filedetails/?id=2984384707) · [Capital Relocation](https://steamcommunity.com/sharedfiles/filedetails/?id=3809286091)
