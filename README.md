# Obsidian 乐谱渲染 (Obsidian Score)

在 Obsidian 中创建和渲染乐谱，使用 Verovio Music Renderer 插件。

## 功能

- 支持多种乐谱格式
- 在 Obsidian 中实时渲染五线谱
- 适合音乐理论笔记和教学

## 支持的格式

| 格式 | 说明 | 推荐度 |
|------|------|--------|
| MusicXML | 标准交换格式，功能完整 | ⭐⭐⭐ 首选 |
| MEI | Music Encoding Initiative | ⭐⭐ |
| PAE | Plaine and Easie Code，紧凑 | ⭐⭐ |
| ABC | 简单记谱法 | ⭐ |

## 使用方法

在 Claude Code 中说：
- "帮我写一个谱例"
- "创建一段乐谱"
- "用五线谱展示这个旋律"

## 示例

````markdown
**C 大调音阶：**

```verovio
<?xml version="1.0" encoding="UTF-8"?>
<score-partwise version="4.0">
  <part-list>
    <score-part id="P1"><part-name>Music</part-name></score-part>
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

## 依赖

- Obsidian
- [Verovio Music Renderer](https://github.com/kpaede/Verovio-Music-Renderer) 插件

## 作者

[@chaye7417](https://github.com/chaye7417)

## 许可证

MIT
