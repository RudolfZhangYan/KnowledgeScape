# 数据来源及许可 / Data Sources & Licensing

基线：V0.20。依据当前 HTML 的「来源」「核验」「关于」声明及 V0.19 核验报告整理。以下许可为内嵌声明所记载的状态，未在本次文档编制中逐项向上游独立复核；不构成再分发授权证明。

## 实际纳入的数据

| 来源 | 用途与改编 | 当前许可记录与待办 |
|---|---|---|
| [eBible 简体和合本](https://ebible.org/cmn-cu89s/) | 经文，移除排版与脚注 | 内嵌声明为公有领域；核实具体版本及适用地区 |
| [CrossWire ChiSB](https://www.crosswire.org/ftpmirror/pub/sword/packages/rawzip/ChiSB.zip)，信望爱来源 | 思高译本，简体转写、去脚注 | 模块标注 Public Domain，未经独立核实；须确认译本权利人及全文再分发权限 |
| [OpenBible.info Bible Geocoding Data](https://github.com/openbibleinfo/Bible-Geocoding-Data) | 地名、经节关联、候选坐标；过滤、中文标注 | 内嵌声明 CC BY 4.0；保留署名、许可链接及修改说明 |
| Robert Rouse · [Theographic Bible Metadata](https://github.com/robertrouse/theographic-bible-metadata) | 人物、亲属、叙事及经节索引；选编、中文题名、过滤缺节 | 内嵌声明衍生数据 CC BY-SA 4.0；核实上游版本，按相同许可共享适用衍生数据 |
| [UBS Bible Routes](https://github.com/ubsicap/ubs-open-license/tree/main/ubs-bible-routes) © United Bible Societies 2023 · Project MARBLE · Leen Ritmeyer | 路线选取、简化、组合、中文标注 | 内嵌声明路线改编 CC BY-SA 4.0；保留完整署名及修改说明 |
| [Natural Earth](https://www.naturalearthdata.com/) 1:10m | 海岸、河湖等基础矢量；裁剪简化 | 内嵌声明公有领域 |
| [Historical Basemaps](https://github.com/aourednik/historical-basemaps) · A. Ourednik 等 | 历史切片裁剪简化；另有编辑手绘疆域 | HTML 附历史数据 GPL v3 全文；核实具体版本、对应源文件及分发义务 |
| [Mapzen Terrain Tiles / Terrarium](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) | AWS 高程瓦片，含 USGS、SRTM、GMTED2010 等；重投影、设色山影 | 按具体上游数据保留署名并核实瓦片再分发条件，不统一认定为公有领域 |
| [The Met Open Access](https://www.metmuseum.org/about-the-met/policies-and-documents/open-access) | 馆藏缩略图及对象链接；另参考历史在位表 | 逐件核实 Open Access / CC0 标识；馆藏图像与文章版权分别处理 |
| 项目编辑资料 | 章题、导读、专题、历史与考古资料卡、部分疆域及区域示意 | 依据各条参考来源核实原创整理与第三方改编的边界 |

许可参考：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)。

## 独立交叉核验参考

下列资料用于 V0.19 重点抽查，不表示整套资料被采集或获得再分发授权。

- [UNESCO 古丘遗址坐标](https://whc.unesco.org/en/list/1108/maps/)：米吉多、夏琐、别是巴。
- [Met 铁器时代年表](https://resources.metmuseum.org/resources/metpublications/pdf/Assyria_to_Iberia_Art_and_Culture_in_the_Iron_Age.pdf#page=17)、[波斯帝国](https://www.metmuseum.org/essays/the-achaemenid-persian-empire-550-330-b-c)：事件与王年。
- [ORACC 两河历史](https://oracc2.museum.upenn.edu/amgg/Mesopotamianhistory/)：两河历史事件及纪年。
- [大英博物馆拉吉浮雕资料](https://www.britishmuseum.org/sites/default/files/2019-09/Arab_World_Resource_Web.pdf#page=27)：拉吉围城背景。
- [卢浮宫米沙碑](https://collections.louvre.fr/en/ark:/53355/cl010120339)：外部文物身份核实，未新增独立资料卡。

## 公开发布前的许可检查

- [ ] 确认两个译本的具体版本及再分发权限；无法确认的文本从公开包移除或改为用户自行导入。
- [ ] 固定各上游数据版本、提交号、下载日期及许可文本；目前尚未完整登记。
- [ ] 核实 GPL 历史底图、CC BY-SA 衍生数据与单文件集成方式的许可兼容性，按需拆分数据及提供对应源文件。
- [ ] 逐件核实馆藏图像及高程数据许可，保留署名、修改说明和来源链接。
- [ ] 为有权授权的原创代码选定许可证，提供第三方声明及必要的构建材料。

**发布状态：待审核。** 不应以 MIT 或其他单一许可证覆盖全部 HTML 内容。公开仓库、Release 和 GitHub Pages 均涉及公开分发；未完成授权审核前，不建议上传当前完整 HTML。可以先发布不含第三方受限内容的项目文档。

版权及来源问题请联系 Rudolf Zhang：rudolfzhang@outlook.com。
