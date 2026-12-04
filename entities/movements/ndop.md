---
id: movement/ndop
uri: urn:ahn:movement/ndop
type: movement
kind: period-style
label_ja: ンドプ
label_en: Ndop
authority:
  wikidata: Q17144276
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "17XX"
  end: null
  display: "ブルックリン美術館は所蔵の王像を c.1760〜1780年の作とする（機関資料）。英語版Wikipediaは伝統の始まりを18世紀後半とする。メトロポリタン美術館には20世紀のクバのンドプ像がある。個々の像が表す王の在位年代（c.1650・c.1710・c.1740）は像の制作年より早い。伝統の始まりと終期は出典で確定できていない"
naming:
  self_identified: true
  named_by: null
  named_when: null
  original_label: "ndop"
  note: "『ンドプ』はクバ王国の言語で当事者が用いる語であり、後代の外部研究者による命名ではない"
claims:
  - {field: time, source: "https://www.brooklynmuseum.org/objects/4791", certainty: scholarly}
  - {field: originated_in, source: "https://www.brooklynmuseum.org/objects/4791", certainty: scholarly}
  - {field: kind, source: "https://www.brooklynmuseum.org/objects/4791", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/mushenge}
relations:
  - {type: diffused_to, target: place/london, certainty: scholarly, source: "https://en.wikipedia.org/wiki/Ndop_(Kuba)"}
  - {type: diffused_to, target: place/new-york-city, certainty: scholarly, source: "https://www.brooklynmuseum.org/objects/4791"}
sources:
  - url: "https://www.wikidata.org/wiki/Q17144276"
    kind: authority
  - url: "https://en.wikipedia.org/wiki/Ndop_(Kuba)"
    kind: reference
    note: "『Ndop (Kuba)』の項。18世紀後半に伝統が始まったとし、王（nyim）が即位儀礼を終えた後に
      制作を発注したと記す。ハンガリー人探検家エミール・トルデーが1907年に大英博物館の資金による
      探検で収集した4体、ベルギーの大臣ジュール・レンキンが1909年に収集した1体（現ブルックリン
      美術館）を記す。ミシェ・ミシャーング・マムブル王（1710年頃在位）のンドプ（1760-1780年制作、
      ブルックリン美術館）を代表例とする"
  - url: "https://www.brooklynmuseum.org/objects/4791"
    kind: institutional
    note: "ブルックリン美術館の作品ページ（Wayback 2025版を2026-12-02に確認）。クバ（ブショング）の作者による王の肖像（ンドプ）を、王権の象徴かつ王と王朝を結ぶものとして王が発注したと記す。所蔵像はc.1760〜1780年、制作地ムシェンゲ（Nsheng、カサイ州）、王ムボ・ムボーシュ（在位c.1650）・ミシェ・ミシャーング・マムブル（c.1710）・コト・アネー（c.1740）のいずれかを表すとし、1909年に王コト・アペがベルギー領コンゴの大臣へ贈った経緯を記す。1961年収蔵"
  - url: "https://www.metmuseum.org/art/collection/search/314090"
    kind: institutional
    note: "メトロポリタン美術館所蔵《Figure: Seated Male (Ndop)》（Kuba peoples、20th century、コンゴ民主共和国、1979.528）。Met Open Access APIで確認（2026-12-02）。ウェブページ自体はアクセス制限のため直接開けていない"
status: verified
updated: 2026-12-02
---

# ンドプ / Ndop

## 定義と範囲

英語版Wikipedia「[Ndop (Kuba)](https://en.wikipedia.org/wiki/Ndop_(Kuba))」はこう記す
（二次情報、原文引用）。

> Figurative sculptures representing different kings (nyim) of the Kuba kingdom.

ンドプは特定の王の顔立ちを写実的に再現したものではなく、理想化された特徴と王の霊性を体現する
彫像とされる。クバ王国（現コンゴ民主共和国、[ムシェンゲ](../places/mushenge.md)を旧都とする）の
王（ニイム）が、即位儀礼を終えた後に制作を発注したと記す。

## kind の判定

`period-style` とした。単一の彫刻家系の血縁継承ではなく、クバ王国という政体の存続期間を通じて、
代々の王が即位のたびに個別に発注し、無名の彫刻家たちが制作を担い続けた点を、
[ノヴゴロド派](novgorod-school-icon-painting.md)や[サンテロ](santero.md)と同型の構造と見た。

## 時間

英語版Wikipedia（二次情報）は伝統の始まりを18世紀後半とする。ブルックリン美術館（機関資料）は、
所蔵の王像を c.1760〜1780年の作とし、表す王の候補（c.1650・c.1710・c.1740年在位）より像の制作年は
遅いとする。メトロポリタン美術館には20世紀のクバのンドプ像（Met Open Access API）がある。
`start` は `17XX` とし、`end` は `null` とした。
**未確認**: 伝統の始まりの年。
**未確認**: 終期。20世紀の作例は確認できたが、制作が現在まで続くかは出典で確かめていない。

## ロンドン・ニューヨークでの収蔵

ハンガリー人探検家エミール・トルデーが1907年、大英博物館の資金による探検でンドプ4体を収集し、
現在大英博物館が所蔵する。ベルギーの大臣ジュール・レンキンが1909年に収集した1体は、現在
ブルックリン美術館（ニューヨーク）が所蔵する。ブルックリン美術館の作品ページは、この像が1909年に王コト・アペから
ベルギー領コンゴの大臣へ贈られ、1961年に同館が収蔵したと記す（制作地はムシェンゲ）。大英博物館の
4体は英語版Wikipediaの記述のみで、大英博物館の記録は**未確認**。これに基づき`relations`へ`diffused_to`を
`place/london`・`place/new-york-city`の双方に張り、africa-sub起源からeurope-west・
americas-northへの接続を記録した。

## 未着手

- ミシェ・ミシャーング・マムブル王ら個々の王、彫刻家（無名）を person エンティティとして
  立てるかどうか
- 個々のンドプ像を work エンティティとして立てるかどうか
- ベルギー王立中央アフリカ博物館所蔵の2体の一次資料での確認
