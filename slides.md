---
theme: seriph
background: background.jpeg
title: Let's go!! Duolin go!!
class: text-center
drawings:
  persist: false
transition: fade
mdc: true
hideInToc: true
lineNumbers: true
---

# Let's go!! Duolin go!!

2026/12/26 presentation for 忘年LT会 2026 - フタコ.dev

@kazu_kichi_67

<div class="abs-br m-6 flex gap-2">
  <a href="https://x.com/kazu_kichi_67" target="_blank" alt="X" title="Open in X"
    class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-logo-x />
  </a>
  <a href="https://github.com/kazu-kichi-67" target="_blank" alt="GitHub" title="Open in GitHub"
    class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-logo-github />
  </a>
</div>

---
layout: center
class: text-center
hideInToc: true
---

# 去年もトップバッターでした

<img src="/last-year.png" class="mx-auto mt-8 w-[85%] rounded shadow-lg" />

<div class="mt-8 text-3xl">
お題は「Duolingoか瞑想か、・・・」
</div>

---
layout: center
class: text-center
hideInToc: true
---

<div class="flex items-center justify-center gap-10">

<div>
  <img src="/meisou.png" class="w-[520px] rounded-lg shadow-lg" />
  <div class="mt-3 text-xl opacity-70">結果、見事に迷走</div>
</div>

<div class="text-5xl">→</div>

<div class="text-5xl leading-tight">
  今年は<br>Duolingo！
</div>

</div>

---
src: ./pages/who-am-i.md
hide: false
---

---
layout: section
---

# というわけで本題


---
layout: section
---

# Duolingoしたことある人ー（ﾊｰｲ🙋‍♂️

---
layout: center
class: text-center
hideInToc: true
---
 
# なぜ始めたのか？
 
<div class="mt-10 text-4xl leading-relaxed">
JJUG CCC の英語セッションを<br>理解したい！
</div>
 
<div v-click class="mt-12 text-4xl leading-relaxed">
↓<br>
今では ベトナムのエンジニア と<br>ハッカソンをやるまでに
</div>

---

## Duolingoってこんなアプリ
 
***
 
<div class="flex gap-8 items-start mt-2">
  <img src="/duolingo-home.jpeg" class="h-80 w-auto rounded-lg" />
  <img src="/duolingo-sections.jpeg" class="h-80 w-auto rounded-lg" />
  <ul class="text-xl leading-loose">
    <li>連続記録 <b>824日</b></li>
    <li>英語スコア <b>119.2</b></li>
    <li>いまは セクション8・ユニット44</li>
    <li>「法廷でアリバイについて話す」</li>
  </ul>
</div>

---
 
## ポイントを稼ぐコツ：3倍の10分を、30分に延ばす
 
***
 
<div class="flex w-full h-14 mt-4 gap-1 text-xl font-bold text-black text-center">
  <div class="w-1/3 bg-amber-300 rounded-l-lg flex items-center justify-center">3倍 10分</div>
  <div v-click="1" class="w-1/3 bg-amber-400 flex items-center justify-center">+10分</div>
  <div v-click="2" class="w-1/3 bg-amber-500 rounded-r-lg flex items-center justify-center">+10分</div>
</div>
 
<div class="grid grid-cols-3 gap-6 mt-5 text-center">
  <div>
    <img src="/duolingo-shop.jpeg" class="w-64 h-58 mx-auto rounded-lg object-cover object-top" />
    <div class="mt-2 text-lg"><b>① ブースト開始</b><br>トリプルXPブースト</div>
  </div>
  <div v-click="1">
    <img src="/duolingo-quests.jpeg" class="w-64 h-58 mx-auto rounded-lg object-cover object-top" />
    <div class="mt-2 text-lg"><b>② ミッションを2つクリア</b><br>10分ずつ延長</div>
  </div>
  <div v-click="2">
    <div class="h-58 flex items-center justify-center"><img src="/duolingo-league.jpeg" class="w-68 rounded-lg" /></div>
    <div class="mt-2 text-lg"><b>③ リーグで1位</b><br>XPで順位争い</div>
  </div>
</div>

---
 
## いつやってるか？
 
***
 
<div class="mt-6">
 
```mermaid {scale: 0.8}
%%{init: {'gantt': {'fontSize': 20, 'sectionFontSize': 20, 'barHeight': 42, 'barGap': 10, 'topPadding': 60, 'leftPadding': 130, 'useWidth': 1080}}}%%
gantt
    title 朝の通勤で30分
    dateFormat HH:mm
    axisFormat %H:%M
    tickInterval 15minute
    section 生活
    子どもの送迎 :done, 08:15, 30m
    通勤 :active, 08:45, 45m
    仕事 :done, 09:30, 30m
    section Duolingo
    3倍 :crit, 08:50, 10m
    +10分 :crit, 09:00, 10m
    +10分 :crit, 09:10, 10m
```
 
</div>
 
<div class="mt-4 text-center text-2xl">通勤とセットにすると、やる気に頼らず続く</div>

---
 
## 良いところ・悪いところ
 
***
 
<div class="grid grid-cols-2 gap-10 mt-6 text-xl leading-loose">
  <div>
    <div class="text-2xl font-bold text-green-400">良いところ</div>
    <ul>
      <li>上位プラン限定だった<b>AIとの会話</b>が、スーパーで使えるように</li>
      <li>間違えてもいいから、とにかくやりまくれる</li>
      <li>アメリカ文化にも触れられる</li>
    </ul>
  </div>
  <div v-click>
    <div class="text-2xl font-bold text-red-400">悪いところ</div>
    <ul>
      <li>スーパープランは入らないと厳しいと思う</li>
      <li>ストーリーが独特</li>
      <li>たまにバグる</li>
    </ul>
  </div>
</div>

---
hideInToc: true
---
 
## アメリカ文化にも触れられる
 
***
 
<div class="flex justify-center items-center gap-8 mt-4">
  <img src="/duolingo-tailgating.jpeg" class="h-80 w-auto rounded-lg" />
  <div v-click>
    <img src="/tailgating-illust.jpeg" class="h-72 w-auto rounded-lg" />
    <div class="mt-3 text-xl text-center">試合前に、駐車場でBBQして盛り上がる文化らしい</div>
  </div>
</div>

---
hideInToc: true
---
 
## ストーリーが独特
 
***
 
<div class="flex justify-center mt-2 h-100 overflow-hidden">
  <Tweet id="2092406842148471179" scale="0.8" conversation="none" />
</div>

---
hideInToc: true
---
 
## たまに出てくる、よくわからない英文
 
***
 
<div class="flex justify-center items-start gap-12 mt-4">
  <div v-click>
    <img src="/duolingo-button.jpeg" class="h-80 w-auto rounded-lg" />
    <div class="mt-3 text-xl text-center">長いし、たぶん一生使わない</div>
  </div>
  <div v-click>
    <img src="/duolingo-cider.jpeg" class="h-80 w-auto rounded-lg" />
    <div class="mt-3 text-xl text-center">サイダー = アップルサイダー？？</div>
  </div>
</div>

---
hideInToc: true
---
 
## たまにバグる
 
***
 
<div class="flex justify-center items-center gap-16 mt-4">
  <img src="/duolingo-bug.jpeg" class="h-96 w-auto rounded-lg" />
  <div class="text-4xl leading-relaxed text-center">
    bath の意味は？
    <div v-click class="mt-6 font-mono text-6xl text-orange-400">&lt;&#42;&gt;</div>
  </div>
</div>

---
hideInToc: true
---
 
# 良いお年を！
 
***
 
<div class="flex justify-center items-center gap-16 mt-4">
  <img src="/duolingo-profile.png" class="h-80 w-auto rounded-lg" />
  <div class="text-center">
    <img src="/duolingo-qr.png" class="h-72 w-auto mx-auto rounded-lg" />
    <div class="mt-3 text-2xl">フレンド募集中</div>
  </div>
</div>
