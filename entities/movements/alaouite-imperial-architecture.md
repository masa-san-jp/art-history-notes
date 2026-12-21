---
id: movement/alaouite-imperial-architecture
uri: urn:ahn:movement/alaouite-imperial-architecture
type: movement
kind: self-declared
label_ja: アラウィー朝帝都建築
label_en: Alaouite Imperial Architecture
authority:
  wikidata: null
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: "この様式区分全体を指すWikidata項目は検索で特定できなかった。中心地
    メクネス自体の項目（Q178663）はplace側のauthorityとして別途登録した"
time:
  start: "1672"
  end: "1727"
  display: "スルターン、ムーレイ・イスマーイール（在位1672-1727年）の治世を範囲とした"
naming:
  self_identified: true
  named_by: null
  named_when: null
  original_label: "Alaouite architecture"
  note: "王朝名『アラウィー』は当事者（アラウィー朝スルターン家）自身が名乗る王朝名であり、
    ムーレイ・イスマーイールが自らの建設事業をこの王朝の名のもとに行ったことは確実である。
    ただし『建築様式』としての運動名を当事者が名乗った記録は確認していない"
claims:
  - {field: time, source: "https://en.wikipedia.org/wiki/Meknes", certainty: scholarly}
  - {field: originated_in, source: "https://en.wikipedia.org/wiki/Meknes", certainty: scholarly}
  - {field: kind, source: "https://en.wikipedia.org/wiki/Meknes", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/meknes}
relations: []
sources:
  - url: "https://www.wikidata.org/wiki/Q178663"
    kind: authority
  - url: "https://en.wikipedia.org/wiki/Meknes"
    kind: reference
    note: "『Meknes』の項（取得日 2026-12-22）。11世紀にアルモラビド朝の軍事拠点として建設され、
      ムーレイ・イスマーイールが1672年の即位後に首都とし、新しい宮殿都市の工事が55年の治世を
      通じて続いたと記す"
  - url: "https://whc.unesco.org/en/list/793/"
    kind: institutional
    note: "UNESCO世界遺産センターのメクネス歴史都市の登録ページ（Wayback 2024版を2026-12-22に確認）。
      ムーレイ・イスマーイールがスペイン＝ムーア風（Spanish-Moorish style）の都市にしたと記し、17世紀マグリブにおける
      イスラーム建築とヨーロッパ建築の融合が今も見られるとする"
  - url: "https://en.wikipedia.org/wiki/Moulay_Ismail"
    kind: reference
    note: "『Moulay Ismail』の項（取得日 2026-12-22）。メクネスの宮殿群の建設は、ルイ14世のヴェルサイユでの工事を知る前に始まっていたと記す"
status: draft
updated: 2026-09-16
---

# アラウィー朝帝都建築 / Alaouite Imperial Architecture

## 定義と範囲

英語版Wikipedia「[Meknes](https://en.wikipedia.org/wiki/Meknes)」（二次情報、取得日2026-12-22）は、
メクネスが11世紀にアルモラビド朝の軍事拠点として建設され、アラウィー朝のスルターン、
ムーレイ・イスマーイールが1672年の即位後にこれを首都としたと記す。同項によると、旧市街の南に
新しい宮殿都市の建設が始まり、工事は55年の治世を通じて続いた。

UNESCO世界遺産センターの「[Historic City of Meknes](https://whc.unesco.org/en/list/793/)」
（機関資料、Wayback 2024版を2026-12-22に確認）は、ムーレイ・イスマーイール（1672〜1727年）が
この都市を「スペイン＝ムーア風（Spanish-Moorish style）」の印象的な都市にし、高い城壁と大門で囲まれ、17世紀マグリブにおける
イスラーム建築とヨーロッパ建築の調和した融合が今も見られると記す。

**未確認**: 城壁の高さ・延長、王宮区画の構成の数値（旧記述の15メートル・40キロメートルは現行の
上記2出典で確認できなかった）。

## kind の判定

`self-declared`とした。単一の統治者（ムーレイ・イスマーイール）の治世という明確な期間・
発注主体に紐づき、[ブルンコヴェネスク様式](brancovenesc-art.md)と同様、スルターン自身が
王朝の名のもとに多数の建設事業を自ら主導した点を重視した。

## 時間・空間

`originated_in`はメクネス（[place/meknes](../places/meknes.md)）。`time`はムーレイ・
イスマーイールの治世（1672-1727年）とした。

## 未着手

- **訂正**: 旧記述はヴェルサイユ宮殿に着想を得たと書いていたが、英語版Wikipedia「Moulay Ismail」は
  メクネスの宮殿群はルイ14世のヴェルサイユでの工事を知る前に始まったと記す。UNESCOもヴェルサイユに
  触れない。着想説は現行の出典で確認できないため削除した。

- ムーレイ・イスマーイールを person エンティティとして立てるかどうか
- 代表的な建造物（バーブ・マンスール門、ヘリ・エッ＝ソウアニ厩舎など）を work エンティティ
  として立てるかどうか
- 文化圏間接続（4経路）: ルイ14世からの外交贈答品（時計）がメクネスに現存する記録は見つけたが、
  これはフランスからモロッコへの一方向の贈答であり、本movement自体がeurope-westへ拡散した
  記録ではないため接続には数えなかった。検索した範囲では、海外美術館収蔵などmena外への
  文書化された接続は確認できない
