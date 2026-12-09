---
id: movement/sukhothai-art
uri: urn:ahn:movement/sukhothai-art
type: movement
kind: period-style
label_ja: スコータイ美術
label_en: Sukhothai Art
authority:
  wikidata: null
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: "『スコータイ美術』全体を指すWikidata項目は検索で特定できなかった。王国自体・
    代表的な寺院ワット・マハータートの項目は別途sourcesに記載した"
time:
  start: "12XX"
  end: "1438"
  display: "スコータイ期。メトロポリタン美術館は収蔵品に「early Sukhothai period（12世紀）」「Sukhothai period（13世紀、14〜15世紀）」を使い、同館年表は1438年にスコータイがアユタヤに併合されたと記す。始期は世紀単位（12世紀）にとどめた"
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: "Sukhothai style"
  note: "地名『スコータイ』を冠した後代の美術史記述による様式区分。当事者がこの名で自らの
    様式を運動として名乗った記録は無い"
claims:
  - {field: time, source: "https://www.metmuseum.org/toah/ht/08/sse", certainty: scholarly}
  - {field: originated_in, source: "https://www.metmuseum.org/toah/ht/08/sse", certainty: scholarly}
  - {field: kind, source: "https://www.metmuseum.org/art/collection/search/39147", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/sukhothai}
relations:
  - {type: diffused_to, target: place/new-york-city, certainty: scholarly, source: "https://www.metmuseum.org/art/collection/search/39102"}
  - {type: influenced_by, target: movement/khmer-art, certainty: scholarly, source: "https://en.wikipedia.org/wiki/Sukhothai_Kingdom"}
sources:
  - url: "https://en.wikipedia.org/wiki/Sukhothai_Kingdom"
    kind: reference
    note: "『Sukhothai Kingdom』の項。13〜14世紀を通じて、スコータイはロッブリー（Lavo）を
      経由してクメール文化から大きく影響を受けたと記す。現存するタ・パー・デーン祠堂、
      ワット・プラ・パーイ・ルアン、ワット・シー・サワーイをこの様式の遺構として挙げる。
      1292年の最古のスコータイ碑文には5系統の称号があり、『カムラテン・アン』『ソムデット』
      はクメール語由来と記す"
  - url: "https://www.wikidata.org/wiki/Q986737"
    kind: authority
    note: "スコータイ市（旧王都）の項目"
  - url: "https://smarthistory.org/sukhothai-walking-buddha/"
    kind: scholarly
    note: "『Sukhothai Walking Buddha』の項（Wayback 2025-12-14版を2026-11-13に確認）。
      歩行仏の創出を13世紀のタイ美術の特徴と記し、大英博物館所蔵の歩行仏を『スコータイ期、
      14世紀』とする。スコータイ王国を『タイ最初の上座部仏教王国』、最大版図を1292年の
      地図で示す。扇形でなく炎形の肉髻にスリランカの影響が明らかと記す。この版には
      『1200-1350年』という年代範囲の記載は無い"
  - url: "https://www.metmuseum.org/art/collection/search/39102"
    kind: institutional
    note: "メトロポリタン美術館収蔵《歩行仏》（タイ）。2026-12-08にMet Open Access API（objects/39102）でculture欄「Thailand」、objectDate「first half of the 13th century」、パブリックドメインを確認（period欄は空）"
  - url: "https://www.metmuseum.org/toah/ht/08/sse"
    kind: institutional
    note: "メトロポリタン美術館 Heilbrunn美術史年表「Southeast Asia, 1400–1600 A.D.」（Wayback 2024版を2026-12-08に確認）。「1438 Sukhothai, a thriving center for ceramics and the production of bronze sculpture, is incorporated into Ayudhya」と記す"
  - url: "https://www.metmuseum.org/art/collection/search/39147"
    kind: institutional
    note: "メトロポリタン美術館収蔵《立像の般若波羅蜜多》。2026-12-08にMet Open Access API（objects/39147）でculture欄「Thailand」、period欄「Sukhothai period」、objectDate「13th century」、パブリックドメインを確認。同館は収蔵品を王朝・都の時代区分で分類している。関連して《ナーガを支えるヤクシャ》（objects/37444）は「early Sukhothai period」12世紀、《仏頭》（objects/39110）は「Sukhothai period」14〜15世紀"
status: verified
updated: 2026-12-08
---

# スコータイ美術 / Sukhothai Art

## 定義と範囲

Smarthistoryの記事「[Sukhothai Walking Buddha](https://smarthistory.org/sukhothai-walking-buddha/)」
（学術資料）はこう記す（二次情報、原文引用）。

> The creation of a walking Buddha image is a distinctive feature of Thai art in the thirteenth
> century.

同記事は、炎形の肉髻にスリランカの影響が明らかだと記す。歩行仏のほかに、坐仏を含む青銅の仏像が
同地で作られた。

## kind の判定

`period-style`とした。単一の血縁・工房ではなく、[スコータイ](../places/sukhothai.md)を都と
する王国の存続期間（12世紀から1438年のアユタヤ併合まで）を通じて、複数世代の鋳造職人が仏像を
制作し続けた点を、[クメール美術](khmer-art.md)・[チョーラ朝ブロンズ](chola-bronzes.md)と
同型の構造と見た。

## ニューヨークでの収蔵

メトロポリタン美術館は《歩行仏》（タイ）を所蔵する。これに基づき`relations`へ
`diffused_to place/new-york-city`を張り、asia-southeast起源からamericas-northへの接続を
記録した。

## クメール美術との関係

英語版Wikipedia「[Sukhothai Kingdom](https://en.wikipedia.org/wiki/Sukhothai_Kingdom)」
（参考資料）は、13〜14世紀を通じてスコータイがロッブリー（Lavo）を経由して
[クメール](khmer-art.md)文化から大きく影響を受けたと記す。現存するタ・パー・デーン祠堂・
ワット・プラ・パーイ・ルアン・ワット・シー・サワーイをこの様式の遺構として挙げ、1292年の
最古のスコータイ碑文にある称号のうち「カムラテン・アン」「ソムデット」がクメール語由来
だとも記す。これに基づき`relations`へ`influenced_by movement/khmer-art`を張った。

## 出典との照合

Smarthistoryの記事（Wayback 2025-12-14版、2026-11-13確認）には「1200-1350年」の範囲も、
歩行仏がインドに先行例を持たないという記述も、スリランカが「最も直接の」影響源だという
記述も見つからなかった。同記事が書くのは、歩行仏の創出を13世紀のタイ美術の特徴とすること、
大英博物館の歩行仏を14世紀とすること、スコータイ王国を最初の上座部仏教王国とすること、
炎形の肉髻にスリランカの影響が明らかなこと、である。

メトロポリタン美術館の資料で時間を確かめた。同館年表は1438年にスコータイがアユタヤに併合されたと記し、
同館収蔵品はタイの青銅像を「early Sukhothai period」（12世紀）、「Sukhothai period」（13世紀、14〜15世紀）と
分類する。このため始期を12世紀（12XX）、終期を1438とし、出典に無かった「1200」「1350頃」は外した。

**未確認**: 歩行仏にインドの先行例が無いという点と、スリランカが最も直接の影響源という点。出典に無いため
本文から外した。**未確認**: スコータイ王国の成立年（伝統的に1238年）。

## 未着手

- 個別の仏像（歩行仏など）を work エンティティとして立てるかどうか
- スコータイ王国の建国年（伝統的に1238年）の一次資料での確認
- スリランカ上座部仏教美術との影響関係を`relations`の`influenced_by`で明示するかどうか
  （対応するスリランカのmovementエンティティが本KBに未整備のため今回は本文の記述にとどめた）
