---
id: movement/bagan-art
uri: urn:ahn:movement/bagan-art
type: movement
kind: period-style
label_ja: バガン美術
label_en: Bagan Art
authority:
  wikidata: Q29317
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "10XX"
  end: "12XX"
  display: "UNESCO世界遺産センター「Bagan」（2026-01-07保存のWayback版を2026-12-06に取得）は、バガン文明の
    頂点を『11〜13世紀』とし、寺院建設は13世紀に頂点に達したと記す。start・endはこの11〜13世紀を
    10XX・12XXで置いた（本KBの世紀表記では11世紀＝10XX）。Smithsonian Magazine（二次情報）は王アノー
    ヤターが1044年に最初のビルマ王国を形成し、1057-1287年に建設が集中したと記すが、1297年頃の終焉を
    含め、年単位の区切りはUNESCOでは確かめていない"
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: "Bagan art"
  note: "地名『バガン（パガン）』を冠した後代の美術史記述による様式区分。当事者（王・職人）
    自身がこの名で自らの様式を運動として名乗った記録は無い"
claims:
  - {field: time, source: "https://whc.unesco.org/en/list/1588/", certainty: scholarly}
  - {field: originated_in, source: "https://whc.unesco.org/en/list/1588/", certainty: scholarly}
  - {field: kind, source: "https://whc.unesco.org/en/list/1588/", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/bagan}
relations:
  - {type: influenced_by, target: movement/pala-art, certainty: hypothesis, source: "https://en.wikipedia.org/wiki/Pala_Empire"}
  - {type: diffused_to, target: place/new-york-city, certainty: scholarly, source: "https://www.metmuseum.org/art/collection/search/39188"}
sources:
  - url: "https://www.wikidata.org/wiki/Q29317"
    kind: authority
  - url: "https://www.smithsonianmag.com/travel/the-architectural-wonders-of-bagan-11363805/"
    kind: reference
    note: "『The Architectural Wonders of Bagan』の記事。王アノーヤターが1044年に最初のビルマ
      王国を形成し、1057-1287年の建設ラッシュで1万を超える仏教建造物が作られたと記す"
  - url: "https://whc.unesco.org/en/list/1588/"
    kind: institutional
    note: "UNESCO世界遺産センターのバガン登録ページ（2026-12-06取得、直接取得ではなくweb.archive.org/web/20260107112853/経由）。ミャンマー中央平原、イラワジ川の湾曲部にある仏教美術・建築の卓越した集積とし、塔・寺院・僧院・巡礼地・遺跡・壁画・彫刻を含むと記す。バガン文明の頂点を11〜13世紀、当時のバガンを地域帝国の都とし、寺院建設は13世紀に頂点に達したと記す。構成資産数は要約欄で『7』、別欄で『8』と記されており、不一致"
  - url: "https://en.wikipedia.org/wiki/Pala_Empire"
    kind: reference
    note: "『Pala Empire』の項（2026-11-30 取得、版1380700178）。「ベンガルとビハールのパーラ朝期の美術は、ネパール・ビルマ・スリランカ・ジャワの美術に影響した」と記し、典拠にStella Kramrisch『Exploring India's Sacred Art』（1994）を挙げる。二次情報"
  - url: "https://www.metmuseum.org/art/collection/search/39188"
    kind: institutional
    note: "メトロポリタン美術館収蔵《立像仏》（ビルマ、パガン期）"
  - url: "https://www.metmuseum.org/art/collection/search/65015"
    kind: institutional
    note: "メトロポリタン美術館収蔵《蓮華座の坐仏》（ビルマ、パガン期、11世紀末、銀・銅象嵌の
      ブロンズ）"
status: verified
updated: 2026-12-06
---

# バガン美術 / Bagan Art

## 定義と範囲

UNESCO世界遺産センター「Bagan」（機関資料、2026-12-06取得）は、バガンを「ミャンマー中央平原、
イラワジ川の湾曲部にある聖なる景観」とし、塔・寺院・僧院・巡礼地・遺跡・壁画・彫刻を含む仏教美術・建築の
集積だと記す。その頂点は「11〜13世紀」で、当時のバガンは地域帝国の都であり、王が最大の施主として
功徳を積む仕組みのもとで寺院建設が増え、13世紀に頂点に達したという。

Smithsonian Magazineの記事（二次情報）は、王アノーヤターが1044年に最初のビルマ王国を形成した後、
1057-1287年の建設ラッシュで1万を超える仏教の塔・寺院・僧院が建てられたと記す。代表例が、王チャンシッター
（在位1084-1113年）により1105年頃建立されたアーナンダ寺院で、バガンで最も優美で保存状態の良い寺院と
される。この記事の年号（1044年、1057-1287年、1297年頃の終焉）はUNESCOの「11〜13世紀」と矛盾しないが、
UNESCOは年単位では記さないため、`start`・`end`には採らなかった。

## kind の判定

`period-style`とした。単一の血縁・工房ではなく、パガン王国という政体の存続期間（UNESCOの11〜13世紀）
を通じて、複数世代の王・職人が仏塔・寺院・壁画・彫刻を制作し続けた点を、
[クメール美術](khmer-art.md)・[スコータイ美術](sukhothai-art.md)と同型の構造と見た。

## ニューヨークでの収蔵

メトロポリタン美術館は、パガン期のブロンズ仏像を複数所蔵する。11世紀末の《蓮華座の坐仏》
（銀・銅象嵌）、12〜13世紀の《立像仏》（銀象嵌）などを含む。これに基づき`relations`へ
`diffused_to place/new-york-city`を張り、asia-southeast起源からamericas-northへの接続を
記録した。

## パーラ朝美術との関係

Wikipedia「Pala Empire」の項は、パーラ朝期のベンガル・ビハールの美術がネパール・ビルマ・
スリランカ・ジャワの美術に影響したと記す。典拠はStella Kramrisch『Exploring India's Sacred Art』
（1994）とされる（二次情報。Kramrisch本文は未確認）。これに基づき`relations`へ
`influenced_by movement/pala-art`を張った。出典がWikipedia経由の二次情報で、Kramrisch本文に届いていないため certainty は `hypothesis` とした。バガンはパーラ朝の
仏教中心地（ナーランダーなど）と同時期の11〜13世紀に当たる。

## 未着手

- 2019年のUNESCO世界遺産登録年は、取得したページ本文では確かめていない
- 構成資産数はUNESCOページの要約欄（7）と別欄（8）で食い違う

- 王アノーヤター、チャンシッターを person エンティティとして立てるかどうか
- 代表的な寺院（アーナンダ寺院など）を work エンティティとして立てるかどうか
- インド・ヒンドゥー寺院からの影響を`relations`の`influenced_by`で明示するかどうか（今回は
  本文の記述にとどめた）
- 下記のパーラ朝美術からの影響について、バガンの具体的な遺構・作品との対応（寺院の平面、
  青銅像の造形など）は確認していない
