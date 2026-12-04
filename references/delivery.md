# 交付、数据与版式

## 主图

沿用用户指定参考（如明末格式），不强制按年分行。节点少的年份合并，按营销阶段或时间顺序均衡排布，减少大段空白；不制造事件填空。

- 顶部：红色关键发行节点概览。同日“首爆／心愿单”“定档／预购”可合为一个节点，不重复列同一日期。
- 下方：日期、事件、场合、关键素材。区分事件与物料；不用每列重复“线上”这种统一标签。只有用户要求时再做线上／线下分泳道。
- 首曝、心愿单、定档、预购、上线等关键日期及文字红色强调；同一版字号、字重与颜色一致。待核节点应有文字状态，不能仅靠颜色表示。
- 未来计划明确“计划／尚未发生”；已宣布未执行的参展默认不混入已执行主时间线。
- 使用短关键词，不把核验过程、来源长链和补充说明堆在主图。未经用户要求，不增加独立补充说明页或页脚。
- 长文本换行不能压住邻列；先调整列距／行数／页面尺寸，避免为挤内容而随意缩小某一年或某一行字体。

## Markdown

包括：作品及版本、覆盖范围、研究截止日、北京时间规则、关键节点摘要、详细节点表、待核事项／必要排除说明及来源。证据说明放这里，不在主图反复解释。

基础字段：

| 北京时间 | 事件 | 场合 | 关键素材／内容 | 状态与核验说明 | 来源 |
|---|---|---|---|---|---|

地区对比另加“发行归属、行为主体、归属依据”。用可点击原始链接；重要时间换算展示原时区与北京时间。红色可用HTML span，兼顾纯文本可读性。

## 数据结构

新建项目可按下列逻辑组织；已有项目保留其字段命名与读取程序，避免为套结构破坏兼容性。未知字段用null，不填推测值。

```json
{
  "title": "作品发行 Timeline",
  "checked": "YYYY-MM-DD",
  "timezone": "Asia/Shanghai",
  "scope": "首曝至正式发售主要节点",
  "nodes": [
    {
      "id": "E001",
      "date": "YYYY-MM-DD",
      "time_basis": "video_published",
      "original_time": null,
      "original_timezone": null,
      "beijing_time": null,
      "date_certainty": "confirmed",
      "event": "首曝／心愿单",
      "occasion": "具名发布会或官方渠道",
      "material": "首曝PV",
      "actor": "具名研发／发行方",
      "publishing_region": null,
      "attribution_basis": null,
      "execution_status": "executed",
      "key": true,
      "note": "证据支持范围与日期说明",
      "sources": ["SRC001"]
    }
  ],
  "sources": {
    "SRC001": {
      "title": "来源标题",
      "url": "原始链接",
      "owner": "来源主体",
      "published": null,
      "accessed": "YYYY-MM-DD",
      "evidence_excerpt": "必要短摘或段落定位",
      "access_level": "original_read"
    }
  }
}
```

推荐枚举：

- `time_basis`：announcement_published、video_published、event_held、preview_published、review_published、platform_unlock。
- `date_certainty`：confirmed、pending；待核日期可显示为“YYYY.MM（日期待核）”。
- `execution_status`：executed、announced、planned、unverified。定档公告已发布是executed，未来发售另设planned；两者不能混为一条已上线记录。
- `access_level`：original_read、official_api、search_excerpt、secondary_report。说明当前实际核验层级。

## 文件与校验

完整timeline默认交付PDF＋PNG＋Markdown＋CSV／JSON；沿用既有HTML预览和ZIP时同步更新。用户只要求一种格式时按其要求，不无端增加交付负担。原始数据随证据包保留，避免含登录信息或令牌。

更新规则：

1. 以当前节点数据为事实源生成展示，保留稳定ID。日期、素材、状态与来源在各文件中一致。
2. 主图不显示的证据可留Markdown，删除展示节点不等于删除来源。
3. 更新现有文件优先；文件被占用时生成清晰命名的新版本，并更新预览／打包指向。交付包仅包含当前生效PDF，避免混入旧稿。
4. 创建或编辑PDF时使用环境中的PDF技能，渲染最新文件并检查字体、红字字重、遮挡、裁切与留白；PDF文本抽取通过不能代替视觉检查。
5. 交付前检查引用文件存在、HTML链接指向正确、CSV／JSON可读、节点ID无重复、ZIP含最新文件。测试以实际生成和核对为主，不为简单文本调整另写镜像实现的测试。
