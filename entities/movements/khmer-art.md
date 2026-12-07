---
id: movement/khmer-art
uri: urn:ahn:movement/khmer-art
type: movement
kind: period-style
label_ja: クメール美術
label_en: Khmer Art
authority:
  wikidata: Q4203993
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "08XX"
  end: "1431"
  display: "アンコール期。メトロポリタン美術館は記念建造物の造営を9世紀末から13世紀とし、1431年を
    アンコール陥落・クメール帝国の終わりとする。802年はWikipediaの記述で、Metでは確かめていないため
    始期は9世紀（08XX）にとどめた"
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: "Khmer art"
  note: "『クメール美術』は民族名『クメール』を冠した後代の美術史記述による括り。本項は
    Wikidata Q4203993（Cambodian art／カンボジア美術全体を指す項目）を典拠として借用しつつ、
    範囲をクメール王朝期（802-1431年）に限定した——現代までのカンボジア美術全体は範囲外とした"
claims:
  - {field: time, source: "https://www.metmuseum.org/toah/ht/07/sse", certainty: scholarly}
  - {field: originated_in, source: "https://www.metmuseum.org/toah/ht/07/sse", certainty: scholarly}
  - {field: kind, source: "https://www.metmuseum.org/art/collection/search/38304", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/angkor}
relations:
  - {type: diffused_to, target: place/paris, certainty: scholarly, source: "https://cambodianess.com/article/the-musee-guimet-and-the-khmer-treasures-of-paris"}
sources:
  - url: "https://www.metmuseum.org/toah/ht/07/sse"
    kind: institutional
    note: "メトロポリタン美術館 Heilbrunn美術史年表「Southeast Asia, 1000–1400 A.D.」（Wayback 2023版を2026-12-08に確認）。「The Khmer capital at Angkor is the center of a powerful, opulent empire」「The Angkor period is noted for the vast number of breathtaking monuments constructed from the late ninth to the thirteenth century」と記す"
  - url: "https://www.metmuseum.org/toah/ht/08/sse"
    kind: institutional
    note: "同「Southeast Asia, 1400–1600 A.D.」（Wayback 2024版を2026-12-08に確認）。「1431 The Thai sack of the capital at Angkor marks the fall of the powerful Khmer empire」と記す"
  - url: "https://www.metmuseum.org/art/collection/search/38304"
    kind: institutional
    note: "メトロポリタン美術館収蔵《ヘーヴァジュラ胸像》。2026-12-08にMet Open Access API（objects/38304）でculture欄「Cambodia」、period欄「Angkor period」、objectDate「late 12th–early 13th century」、パブリックドメインを確認。同館は収蔵品を王朝・都の時代区分で分類している"
  - url: "https://www.wikidata.org/wiki/Q4203993"
    kind: authority
  - url: "https://en.wikipedia.org/wiki/Khmer_art"
    kind: reference
    note: "『Cambodian art』（英語版記事名はKhmer_art）の項。最も広く認知される時代がクメール
      王朝期（802-1431年）とし、アンコール・ワット（12世紀）を代表例に、規模・豊かさ・
      石彫の精緻さを特徴とすると記す"
  - url: "https://cambodianess.com/article/the-musee-guimet-and-the-khmer-treasures-of-paris"
    kind: reference
    note: "パリのギメ美術館のクメール・コレクションが、1888年のエミール・ギメによる収集と
      旧トロカデロ・インドシナ博物館（ルイ・ドラポルトが着手）のコレクションを1927-31年に
      統合して成立し、カンボジア国外では最大・最も網羅的なクメール美術コレクションと
      なったと記す"
status: verified
updated: 2026-12-08
---

# クメール美術 / Khmer Art

## 定義と範囲

英語版Wikipedia「[Khmer art](https://en.wikipedia.org/wiki/Khmer_art)」（記事名はCambodian art）
はこう記す（二次情報、原文引用）。

> The most widely recognized period of Cambodian art is that of the Khmer Empire (802–1431),
> especially in the area around Angkor and the 12th-century temple-complex of Angkor Wat.

同項はクメール美術の影響が東南アジア全域に及んだと記す。本項では、カンボジア美術の全時代を
扱うのではなく、クメール王朝期（802-1431年、[アンコール](../places/angkor.md)を中心地とする）
に範囲を限定した。

## kind の判定

`period-style`とした。単一の血縁・工房ではなく、クメール王朝という政体の存続期間を通じて、
複数世代の石工・彫刻家が寺院建築・彫刻を制作し続けた点を、[モスクワ派](moscow-school-icon-painting.md)・
[サンテロ](santero.md)と同型の構造と見た。

## 時間の照合

メトロポリタン美術館のHeilbrunn年表は、アンコールのクメール帝国について、記念建造物が9世紀末から
13世紀に造営されたと記し、1431年にタイ勢がアンコールを攻略してクメール帝国が衰えたと記す。終期1431は
この年表で確認した。始期は、Wikipediaの802年（上の引用）をMetの資料では確かめられないため、
09世紀を指す`08XX`とした。

## パリでの収蔵

パリのギメ美術館のクメール・コレクションは、1888年のエミール・ギメによる収集と、旧トロカデロ・
インドシナ博物館（ルイ・ドラポルトが着手）のコレクションを1927-31年に統合して成立した。
Cambodianess誌の記事はこう記す（二次情報）。

> The Khmer art collection at Guimet ... is the largest in the West.

これに基づき`relations`へ`diffused_to place/paris`を張り、asia-southeast起源からeurope-west
への接続を記録した。

## 未着手

- アンコール・ワット、アンコール・トム（バイヨン）を work エンティティとして立てるかどうか
- クメール王朝の歴代王を person エンティティとして立てるかどうか
- 802年（始期）の一次資料での確認。Metは1431年の陥落までしか確認できなかった
- 802-1431年より後（ポスト・アンコール期）のカンボジア美術は本項の範囲外とし、別movementとして
  立てるべきかどうか
