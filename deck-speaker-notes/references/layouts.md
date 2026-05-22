# 幻灯片布局速查

## 模式 A：三列卡片（理由/优势/功能）

```html
<section class="slide" data-slide="0" data-notes="第一页的口播文案写在这里……">
  <div class="eyebrow reveal">小标题</div>
  <h1 class="h-hero reveal reveal-d1">主标题第一行<br>主标题第二行</h1>
  <p class="lead reveal reveal-d1">引导语，一句话概括。</p>

  <div class="reasons-grid">
    <div class="reason-card reveal reveal-d2">
      <div class="reason-num">01</div>
      <h3>卡片标题</h3>
      <p>卡片描述文字，说明这个理由的细节。</p>
    </div>
    <div class="reason-card reveal reveal-d3">
      <div class="reason-num">02</div>
      <h3>卡片标题</h3>
      <p>卡片描述文字。</p>
    </div>
    <div class="reason-card reveal reveal-d4">
      <div class="reason-num">03</div>
      <h3>卡片标题</h3>
      <p>卡片描述文字。<br><span class="price-tag">重点标签</span> 补充说明</p>
    </div>
  </div>
</section>
```

## 模式 B：两列对比（区别/对比/关系）

```html
<section class="slide" data-slide="1" data-notes="第二页的口播文案……">
  <div class="eyebrow reveal">小标题</div>
  <h2 class="h-xl reveal reveal-d1">主标题第一行<br>主标题第二行</h2>

  <div class="compare-grid">
    <div class="compare-box reveal reveal-d2">
      <h3>左侧标题</h3>
      <ul>
        <li>列表项一</li>
        <li>列表项二</li>
        <li>列表项三</li>
      </ul>
    </div>
    <div class="compare-box reveal reveal-d2">
      <h3>右侧标题</h3>
      <ul>
        <li>列表项一</li>
        <li>列表项二</li>
        <li>列表项三</li>
      </ul>
    </div>
  </div>

  <div class="shared-bar reveal reveal-d3">
    <span class="tag">标签</span>
    总结性的一句话，概括两者关系。
  </div>
</section>
```

## 模式 C：单列正文

```html
<section class="slide" data-slide="0" data-notes="口播文案……">
  <div class="eyebrow reveal">小标题</div>
  <h1 class="h-hero reveal reveal-d1">大标题</h1>
  <p class="lead reveal reveal-d1">正文内容。</p>
</section>
```

## 重点标签

```html
<span class="price-tag">¥6 / 百万 token</span>
<span class="code-inline">Ctrl+K</span>
```

## data-notes 属性

在 `<section class="slide">` 上加 `data-notes="..."` 设置默认口播文案。用户后续在 textarea 中修改的内容会覆盖此默认值并自动保存到 localStorage。

## 动画延迟参考

| 类名 | 延迟 | 用途 |
|------|------|------|
| `.reveal` | 0s | 第一个出现（小标题） |
| `.reveal-d1` | 0.08s | 跟小标题一起（主标题、引导语） |
| `.reveal-d2` | 0.45s | 第一批内容（第一列卡片、对比左列） |
| `.reveal-d3` | 0.8s | 第二批内容（第二列卡片、总结条） |
| `.reveal-d4` | 1.15s | 第三批内容（第三列卡片） |
