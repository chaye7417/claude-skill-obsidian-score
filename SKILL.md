---
name: obsidian-score
description: 在 Obsidian 中创建乐谱和谱例，使用 Verovio Music Renderer 插件渲染 MusicXML、MEI、PAE 或 ABC 格式的乐谱。当用户提到"谱例"、"乐谱"、"五线谱"、"Verovio"、"MusicXML"、"MEI"时触发。
---

# Obsidian 乐谱渲染技能

本技能用于在 Obsidian 中创建和渲染乐谱，使用 [Verovio Music Renderer](https://github.com/kpaede/Verovio-Music-Renderer) 插件。

## 核心规则

- **所有格式统一使用 `verovio` 代码块**
- **不要在乐谱内部写标题**（如 ABC 的 `T:` 或 MusicXML 的 `<work-title>`），标题应在 Markdown 中用标题或加粗文字表示

## 支持的格式（按优先级排序）

1. **MusicXML**（首选，标准交换格式，功能完整）
2. **MEI**（Music Encoding Initiative，XML 格式）
3. **PAE**（Plaine and Easie Code，紧凑格式）
4. **ABC 记谱法**（需征得用户同意后才能使用）

**重要：优先使用 MusicXML 格式生成乐谱。如果必须使用 ABC 记谱法，需先征得用户同意。**

## 示例（MusicXML）

````markdown
**示例旋律：**

```verovio
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE score-partwise PUBLIC "-//Recordare//DTD MusicXML 4.0 Partwise//EN" "http://www.musicxml.org/dtds/partwise.dtd">
<score-partwise version="4.0">
  <part-list>
    <score-part id="P1"><part-name></part-name></score-part>
  </part-list>
  <part id="P1">
    <measure number="1">
      <attributes>
        <divisions>1</divisions>
        <clef><sign>G</sign><line>2</line></clef>
      </attributes>
      <note><pitch><step>C</step><octave>4</octave></pitch><duration>1</duration><type>quarter</type></note>
      <note><pitch><step>D</step><octave>4</octave></pitch><duration>1</duration><type>quarter</type></note>
      <note><pitch><step>E</step><octave>4</octave></pitch><duration>1</duration><type>quarter</type></note>
      <note><pitch><step>F</step><octave>4</octave></pitch><duration>1</duration><type>quarter</type></note>
    </measure>
  </part>
</score-partwise>
```
````

## 可选渲染参数

- `scale` - 缩放比例
- `font` - 字体设置
- `breaks` - 换行控制
- `measureRange` - 小节范围

## 参考资料

- [Verovio Music Renderer 插件](https://github.com/kpaede/Verovio-Music-Renderer)
- [MusicXML 规范](https://www.musicxml.com/)
- [MEI 规范](https://music-encoding.org/)
