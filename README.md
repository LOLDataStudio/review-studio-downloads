<a name="review-studio"></a>

<h1 align="center">
  <img src="assets/lds-desktop.png" width="54" align="absmiddle" alt=""> <picture><source media="(prefers-color-scheme: dark)" srcset="assets/lds-dark-inline.svg"><img src="assets/lds-light-inline.svg" width="244" align="absmiddle" alt="LOL Data Studio"></picture>
</h1>

<a name="作者"></a>

<p align="center">
  作者 · <a href="https://github.com/MedusaFjd">MedusaFjd</a> · <a href="https://github.com/YuanWiz">YuanWiz</a>
</p>

<p align="center">
  查职业赛事、研究选手排位，结合自己的训练赛准备下一场 BP。
</p>
<p align="center">
  <strong><a href="https://loldatastudio.cn/download/LOLDataStudio-Formal-3.7-Online-20261226-r2.exe">下载正式版 3.7 · Windows x64</a></strong> ·
  <a href="https://github.com/LOLDataStudio/review-studio-downloads/releases/download/formal-3.7-20261226/LOLDataStudio-Formal-3.7-Online-20261226-r2.exe">GitHub 下载</a>
</p>
<p align="center">
  <a href="https://loldatastudio.cn/">官网</a> ·
  <a href="#下载与安装">安装</a> ·
  <a href="#资料库">资料库</a> ·
  <a href="#训练赛与复盘">训练赛</a> ·
  <a href="USER-GUIDE.md">指南</a> ·
  <a href="CHANGELOG.md">更新日志</a>
</p>

![Worlds 赛事时间线，左侧是瑞士轮积分和每轮对手，右侧是淘汰赛对阵图](assets/readme-37/world.webp)

本页展示正式版 3.7 的「朱红」主题。赛事和版本截图使用安装包内的公开资料，排位、训练赛和 BP 方案使用演示数据。

## 下载与安装

**升级到 3.7 需要下载完整安装包，软件内不会推送这个版本。**

1. 从上方任选一个下载地址，或在 [GitHub 发布页](https://github.com/LOLDataStudio/review-studio-downloads/releases/tag/formal-3.7-20261226) 的 **Assets** 中下载安装包。
2. 如果已经装过正式版，先保存工作、备份资料并退出软件。无需卸载，也不要删除原目录。
3. 运行安装包。升级时确认向导找到原正式版目录，再点「开始安装」。首次使用需要联网。

覆盖安装会保留资料、截图、草稿、设置和仍有效的已保存登录。临时登录可能需要重新登录。旧版默认目录可能在安装后改名为 `LOL Data Studio`，可从桌面或开始菜单打开。

<details>
<summary>核对安装包文件名、大小和 SHA-256</summary>

两个下载地址提供同一个文件。此安装包未使用 Windows 发布者证书签名。

| 项目 | 正式版 3.7 |
| --- | --- |
| 发布日期 | 2026 年 12 月 26 日 |
| 文件名 | `LOLDataStudio-Formal-3.7-Online-20261226-r2.exe` |
| 大小 | 166,078,463 字节 |

在安装包所在目录打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\LOLDataStudio-Formal-3.7-Online-20261226-r2.exe
```

将输出中的 `Hash` 与下方的值对照，字母大小写不影响结果。

```text
7f68d9c5dc43116832811331825f8c1fdf8f1fff627ad01882f825b02bb7d77f
```

</details>

## 资料库

[赛程与战绩](#职业赛事资料) · [跨赛段 BP](#跨赛段禁选) · [英雄和选手](#英雄和选手统计) · [赛区总览](#赛区总览) · [韩服排位](#排位总览) · [版本改动](#版本更新)

### 职业赛事资料

从侧栏打开 **LPL、LCK 或 Worlds**，选择赛季。时间线把两个赛段放在一起，左右拖动能切换赛事，单张赛表可以放大。页首的 Worlds 示例中，左侧能查瑞士轮每一轮的对手，右侧能看晋级队伍在淘汰赛的路线。

![LCK 时间线并排显示季后赛入围赛和赛季季后赛](assets/readme-37/lck.webp)

想看一场系列赛每局怎么打，点赛段下方的 **Match History**。每一行是一局，能对照版本、选边、双方阵容和禁选顺序。

<details>
<summary>查看 LPL 全球总决赛资格赛的 12 局比赛记录</summary>

![资格赛按局列出双方战队、禁用英雄、选用英雄和出场选手](assets/readme-37/history.webp)

</details>

### 跨赛段禁选

点赛段下的 **Picks & Bans**，默认只看这个赛段。比如从 LPL 全球总决赛资格赛进入，点「筛选赛段」，再勾选年度总决赛，就能把资格赛的 12 局和年度总决赛的 55 局合在一起看。

![筛选赛段时已勾选年度总决赛和全球总决赛资格赛，工具栏显示合计 67 局](assets/readme-37/stages.webp)

赛段列表只列当前赛季、同一赛区的赛事。可以继续筛选战队和英雄，切到「横向展示」，看某个英雄在第几手被选走或禁用。

![切到横向展示后，按日期和局次对照两个赛段的禁选顺序](assets/readme-37/merged.webp)

### 英雄和选手统计

同样一组比赛，可以从两个角度查。点 **Champion Stats** 看英雄的 BP 率、胜负和常用位置。点 **Player Stats** 按分路比较选手的 KDA、分均补刀、视野、经济和伤害。点表格里可打开的场次数字，可在副屏回看对应对局。

<details>
<summary>对照年度总决赛的两张统计表，55 局涉及 97 位英雄、51 位选手</summary>

**Champion Stats**　按战队、选手或英雄筛选，看出场、胜率和每局表现。

![年度总决赛单个赛段的英雄统计，包含 BP 率、场次、胜率和伤害等数据](assets/readme-37/champions.webp)

**Player Stats**　同赛段下切换分路，比较选手在各项指标上的表现。

![年度总决赛单个赛段的选手统计，按战队和选手列出场次与表现](assets/readme-37/proplayers.webp)

</details>

### 赛区总览

先选赛区，再按赛段、版本和战队缩小范围。切到 **看英雄**，可以按分路比较出场率、BP 率和近期表现。

![看英雄页面的分路热门榜和近期表现](assets/readme-37/region.webp)

想知道兰博遇到谁更难打，点热门榜的兰博，再展开上路。左侧按对位英雄列出场次和胜率，右侧是净胜场走势、装备和符文。点可查看的场次数字，在副屏继续筛选装备、查看逐局详情。

![上路兰博的对位明细，左侧是对手英雄和使用选手，右侧是净胜场、装备和符文](assets/readme-37/lane.webp)

切到 **看队伍**，可以在相同范围内对照大场、小局、净胜场、分局胜率和常用禁选。往下还能看选边与选图、比赛时长分布和选手数据。

![看队伍页面左侧是战队综合战绩，右侧是最常禁用和选用的英雄](assets/readme-37/teams.webp)

### 排位总览

排位页显示 LPL 和 LDL 选手的韩服战绩，LPL 自由人不计入名单和统计。左侧查看每支队伍的选手、段位和对局状态，右侧对照排位数量、战队排名和英雄使用情况。赛区统计默认看最近 30 天，也能切换到最近一年。

![排位总览示例，左侧是模拟选手和对局状态，右侧是近 30 天的赛区统计](assets/readme-37/ranking.webp)

打开「队伍战绩」，可以在最近 200 局和最近一年之间切换，按版本、位置或账号查单局阵容、符文和装备。在「账号来源」点击韩服 ID，会直达该账号的 DeepLOL 详情页。同一选手的多个 ID 可以分别打开。

### 版本更新

「资料库 → 版本更新」把正式服和测试服的改动按分路排列。点英雄查历史，点技能比较各等级数值。右侧可查看近十次改动中增强和削弱各占多少。想边查版本边看比赛，右键侧栏的「版本更新」，选「在新窗口打开」。

![按分路查看测试服与正式服的英雄改动，右侧对照增强和削弱记录](assets/readme-37/patch.webp)

## 训练赛与复盘

新建记录时，软件沿用本队最后录入的日期、版本和对手。换了对手可以直接改。还没打完也能保存，胜负留空的局只计出场，胜率按已填胜负的局数计算。

展开 **BP＋KDA**，对照双方的禁选顺序、选手、英雄和战绩。右侧支持粘贴截图，双击查看大图。

![训练赛记录展开 BP＋KDA，左侧看禁选，中间对照双方选手和战绩，右侧粘贴截图](assets/readme-37/panel.webp)

点行末「更多 → 复盘」，可在对线时间轴标注前 20 分钟的细节，也能在团队事件里记录全场的资源争夺和团战。

![从第一条小龙到后期团战，时间轴和事件详情按发生时间对应](assets/readme-37/review.webp)

## 选手与英雄数据

在「选手数据」点上路选手的常用英雄纳尔，上路一列就只看他用纳尔的 10 场，战绩为 6 胜 4 负。其他四个位置仍显示各自的 66 场。再次点纳尔即可恢复。

![上路选手按纳尔筛选后显示 10 场、60% 胜率和 5.20 KDA，其他位置保持原样](assets/readme-37/filtered.webp)

要找具体对局，可在「对线情况总览」按分路、英雄和对手筛选，展开比赛回看时间轴。想查某个英雄谁用得多，到「英雄数据」按队伍、位置、选手或版本查看。

## 英雄池与 BP 模拟

「英雄优先级」按分路整理英雄池，拖动调整顺序，右键标记绝活或已使用的英雄。「BP 总览」可以并排看多局禁选，也可以切换到横向展示，固定高亮关注的英雄。

在「BP 模拟」把首局和换边方案放在一起，分别安排禁选、备选和两轮选人思路。打印时勾选需要带到现场的方案，每局一页。

![首局和换边两套 BP 方案，主选旁边留有备选，中间分别记录两轮选人思路](assets/readme-37/bp.webp)

## 团队协作

成员加入团队后，按权限查看或编辑训练赛和备战资料。点击主屏右上角的在线人数可查看公开在线成员。管理员可以审批入队申请、核对操作记录并恢复符合条件的修改。

## 最近更新

- **连续录入训练赛**　点「新增训练赛」，原有记录随录入区一起下移。取消后收起录入区，未保存的内容会清除。切到 BP 总览再回来，列表保留滚动位置。
- **查看对位战绩**　筛选对手的英雄时，胜负和胜率统一按己方统计。例如点对位上路的纳尔，就能看到本队打纳尔赢了几局。
- **追踪选手排位**　排位总览跟随已发布的战队名单更新。右键可定位的选手就能跳到战队选手库。在「账号来源」点任意一个韩服 ID，直接打开该账号的 DeepLOL 战绩。

[完整更新记录](CHANGELOG.md) · [历次发布](https://github.com/LOLDataStudio/review-studio-downloads/releases)

## 使用指南

[打开使用指南](USER-GUIDE.md)，按页面查找详细步骤、快捷操作和统计说明。
