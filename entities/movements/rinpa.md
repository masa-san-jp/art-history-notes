---
id: movement/rinpa
uri: urn:ahn:movement/rinpa
type: movement
kind: retrospective
label_ja: 琳派
label_en: Rimpa school
authority:
  wikidata: Q3179819
  aat: "300106734"
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "1600~"
  end: "18XX"
  display: 17世紀初頭〜19世紀（Wikidata の inception は1600年。終期は未確認）
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: 琳派
  note: 尾形光琳の一字から作られた呼称で、当事者が名乗った名ではない。光琳派・宗達光琳派とも呼ばれる（Wikidata Q3179819 の日本語記述）。Getty AAT の見出し語は Sōtatsu-Kōrin School（300106734）。「琳派」という語がいつ誰によって定着したかは未確認
claims:
  - {field: time, source: "https://www.metmuseum.org/it/essays/rinpa-painting-style", certainty: scholarly}
  - {field: originated_in, source: "https://www.metmuseum.org/it/essays/rinpa-painting-style", certainty: scholarly}
  - {field: kind, source: "https://www.metmuseum.org/it/essays/rinpa-painting-style", certainty: scholarly}
space:
  - {role: originated_in, target: place/kyoto}
  - {role: active_in, target: place/tokyo}
relations:
  - {type: influenced_by, target: movement/yamato-e, certainty: scholarly, source: "https://jpsearch.go.jp/en/gallery/ndl-JBpERWwDqYZ"}
  - {type: diffused_to, target: place/new-york-city, certainty: scholarly, source: "https://www.metmuseum.org/art/collection/search/44896"}
sources:
  - url: "https://www.wikidata.org/wiki/Q3179819"
    kind: authority
  - url: "https://www.getty.edu/research/tools/vocabularies/aat/"
    kind: authority
  - url: "https://jpsearch.go.jp/en/gallery/ndl-JBpERWwDqYZ"
    kind: authority
  - url: "https://www.ndl.go.jp/kaleido/entry/20/2.html"
    kind: authority
  - url: "https://www.metmuseum.org/it/essays/rinpa-painting-style"
    kind: institutional
  - url: "https://www.metmuseum.org/art/collection/search/44896"
    kind: institutional
    note: "メトロポリタン美術館収蔵、尾形光琳《鶴と松と竹（Cranes, Pines, and Bamboo）》（日本、18世紀初頭、1975.268.62, .63、ハリー・G・C・パッカード・コレクション寄贈ほか、1975年、isPublicDomain: true）。2026-12-28にMet Open Access APIで取得"
images:
  - url: https://images.metmuseum.org/CRDImages/as/original/DT231.jpg
    source_page: https://www.metmuseum.org/art/collection/search/39664
    rights_source: https://www.metmuseum.org/art/collection/search/39664
    license: cc0
    note: "尾形光琳《八橋図》（Irises at Yatsuhashi）、江戸時代18世紀。メトロポリタン美術館蔵（isPublicDomain: true）"
  - url: https://www.artic.edu/iiif/2/13c3192f-2844-7eb9-4db5-3cd7ce4eb66a/full/843,/0/default.jpg
    source_page: https://www.artic.edu/artworks/35620
    rights_source: https://www.artic.edu/artworks/35620
    license: cc0
    note: "俵屋宗達《牡丹・木蓮・蒲公英図》（Peonies, Magnolia, and Dandelions）。シカゴ美術館蔵（is_public_domain: true）"
status: verified
updated: 2026-12-28
---

# 琳派 / Rimpa school

## 定義と範囲

本阿弥光悦と俵屋宗達に始まり、尾形光琳が発展させ、酒井抱一らが江戸に定着させた系統
（[Wikidata Q3179819](https://www.wikidata.org/wiki/Q3179819) の日本語記述。**二次情報**）。

典拠: Wikidata `Q3179819`（instance of は `school of painting` のみ）／Getty AAT `300106734`

## 大和絵との関係

国立国会図書館のJapan Searchは、琳派が伝統的な大和絵の画風を踏まえながら、大胆な構図、豊かな
意匠性、装飾性を特徴としたと説明している
（[Japan Search](https://jpsearch.go.jp/en/gallery/ndl-JBpERWwDqYZ)）。これは大和絵という長期に
わたる様式全体と琳派を同一視する記述ではなく、琳派が既存の大和絵の画風を参照して独自の装飾表現を
展開したという関係である。そのため、琳派から[大和絵](yamato-e.md)へ `influenced_by` を張る。

## kind の判定 — なぜ `lineage-school` ではなく `retrospective` か

狩野派と並べると同じ「派」に見えるが、成り立ちが違う。

| | 狩野派 | 琳派 |
|---|---|---|
| 継承の形 | 血縁・養子・工房の徒弟制 | **私淑**（世代を跨いで慕い、様式を受け継ぐ） |
| 制度としての実体 | ある（奥絵師として幕府に仕える組織） | 無い |
| 世代の連続 | 途切れない | **宗達と光琳の間に約100年の隔たり** |
| Wikidata の分類 | `family` + `art movement` + `school of painting` | `school of painting` のみ |

継承が制度ではなく私淑である以上、**当事者たちが1つの集団として存在したわけではない**。
「琳派」という括りは後から外側で作られたものなので `retrospective` とした。
呼称そのものも尾形光琳の一字から作られた後代の語で、当事者が名乗った名ではない。

**Getty AAT の見出し語が「Sōtatsu-Kōrin School」であること自体が、命名の歴史的バイアスの実例。**
誰を中心に置くかで名前が変わる（宗達光琳派／光琳派／琳派）。だから `naming.original_label` に原語を
保存し、見出し語には従属しない。

**未確認**: 「琳派」という語の定着時期と命名者。近代の美術史記述の中で成立したと考えられるが、
一次資料に当たっていない。当たった時点で `naming.named_by` と `named_when` を埋め、
`kind` の判定根拠もそこに差し替える。

## 時間

Wikidata の inception は1600年。精度は不明なので EDTF では `1600~`。
終期は `18XX` としたが、**これは幅を示しているだけで根拠が弱い**——江戸琳派（酒井抱一）以降、
近代の日本画へどう繋がるかを読んでいない。

## 空間

発生地を京都とした（本阿弥光悦・俵屋宗達の活動地）。**一次資料は未確認。**
国立国会図書館は、酒井抱一とその絵画を継承する画家らが活動のフィールドを江戸に置いたため、後に
「江戸琳派」と呼ばれたと説明している。したがって、江戸（現東京）を `active_in` として記録する
（[国立国会図書館](https://www.ndl.go.jp/kaleido/entry/20/2.html)）。これは江戸琳派の担い手・作品を
個別エンティティとして網羅したことを意味しない。

### 域外での受容地点——ニューヨーク

動いたのは**物**である。メトロポリタン美術館は尾形光琳《鶴と松と竹（Cranes, Pines, and Bamboo）》
（日本、18世紀初頭、1975.268.62, .63、ハリー・G・C・パッカード・コレクション寄贈ほか、1975年）を収蔵し、
作者を「Ogata Kōrin」、文化を「Japan」と記録している
（[Met 44896](https://www.metmuseum.org/art/collection/search/44896)、取得元: Met Open Access API、
2026-12-28、isPublicDomain: true）。`diffused_to place/new-york-city` は**琳派の主要画家の作例が
域外（americas-north）の美術館に入っている収蔵地点**を記録するにとどめ、ニューヨークの美術運動への
影響は主張しない。

**未確認**: 作例が日本からニューヨークへ渡った経路・年代。Met の記録は寄贈の年（1975年）までしか示さない。

## 未着手

- 担い手（本阿弥光悦・俵屋宗達・尾形光琳・酒井抱一）の person エンティティ
- 作品（証拠）——光琳《紅白梅図屏風》は「調和」の観点でも読む価値がある
- 江戸琳派の担い手・作品（個別エンティティ）と、近代日本画への接続
- 狩野派との対比は、この2件が揃った時点で overviews 側に書ける（並行関係はエッジにしない）
