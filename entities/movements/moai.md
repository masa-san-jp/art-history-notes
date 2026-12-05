---
id: movement/moai
uri: urn:ahn:movement/moai
type: movement
kind: retrospective
label_ja: モアイ
label_en: Moai
authority:
  wikidata: Q20350
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "10XX"
  end: "16XX"
  display: "UNESCO世界遺産センター「Rapa Nui National Park」（2026-01-02保存のWayback版を2026-12-06に取得）は、東ポリネシアからの小集団の入植が紀元後1千年紀の終わり近くで、その文化がアフ（祭壇）と祖先を表すモアイに表れたのは『11世紀から17世紀』だと記す。start・endはこの11〜17世紀を10XX・16XXで置いた（本KBの世紀表記では11世紀＝10XX）。同ページの日本語要旨は『10世紀～16世紀』と1世紀ずれており、日本語版の数え方は未確認。個別像の年代は別問題で、ホア・ハカナナイアは1000〜1200年頃と推定されるが科学的年代測定は無いとされる（英語版Wikipedia、二次情報）"
naming:
  self_identified: true
  named_by: null
  named_when: null
  original_label: "moai"
  note: "『モアイ』はラパ・ヌイ語で『像』を意味する語で、当事者（ラパ・ヌイの人々）自身が用いる
    呼称である。ただし『運動・様式』としての集団的な名乗り・綱領があったわけではなく、個々の像に
    与えられた対象名である点で、西洋の-ismのような宣言的movementとは性質が異なる"
claims:
  - {field: time, source: "https://whc.unesco.org/en/list/715", certainty: scholarly}
  - {field: originated_in, source: "https://whc.unesco.org/en/list/715", certainty: scholarly}
  - {field: kind, source: "https://whc.unesco.org/en/list/715", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/rapa-nui}
relations:
  - {type: diffused_to, target: place/london, certainty: scholarly, source: "https://en.wikipedia.org/wiki/Hoa_Hakananai%27a"}
sources:
  - url: "https://www.wikidata.org/wiki/Q20350"
    kind: authority
  - url: "https://whc.unesco.org/en/list/715"
    kind: institutional
    note: "UNESCO世界遺産センター『Rapa Nui National Park』（2026-12-06取得、直接取得は403のためweb.archive.org/web/20260102045516/経由）。東ポリネシアからの入植、アフとモアイの文化が11〜17世紀に表れたこと、モアイを祖先を表す巨像とし、高さ2〜20m・多くが黄褐色の溶結凝灰岩から玄武岩製のトキ（手斧）で切り出されたこと、ラノ・ララクなどの採石場、約900体・300超のアフと記す。英語本文は『約900体』で、Wikipediaの887体とは数が異なる"
  - url: "https://en.wikipedia.org/wiki/Moai"
    kind: reference
    note: "『moai』の項。祖先を記念して彫られたと考えられ、紀元1000年頃から17世紀後半まで、
      887体が数百年かけて切り出され・彫られ・立てられたと記す"
  - url: "https://en.wikipedia.org/wiki/Hoa_Hakananai%27a"
    kind: reference
    note: "『Hoa Hakananai'a』の項。1000〜1200年頃の制作と推定されるが科学的年代測定は無いとし、
      1868年に英国艦船HMSトパーズの乗組員がラパ・ヌイのオロンゴから持ち去り、1869年に大英博物館
      （ロンドン）へ収蔵された経緯を記す"
status: verified
updated: 2026-12-06
---

# モアイ / Moai

## 定義と範囲

英語版Wikipedia「[moai](https://en.wikipedia.org/wiki/Moai)」はこう記す（二次情報、原文引用）。

> The moai were carved by the Rapa Nui people ... probably to commemorate ancestors.

887体の巨石像が、[ラパ・ヌイ](../places/rapa-nui.md)（通称イースター島）のラノ・ララクという
火山口内外の凝灰岩採石場から、玄武岩製の手斧を使って切り出された（Wikipedia、二次情報）。

UNESCO世界遺産センターの「Rapa Nui National Park」（機関資料、2026-12-06取得）は、モアイを
「祖先を表す巨像（colossal statues representing ancestors）」とし、高さ2〜20m、大半が黄褐色の
溶結凝灰岩から玄武岩製のトキで切り出され、約900体が確認されていると記す。像数はWikipediaの887体と
一致せず、数え方の違いは未確認。**未確認**: 1995年の世界遺産登録年は、取得したUNESCOページの本文に
見当たらなかったため、一次資料では確かめていない。

## kind の判定

`kind`は`retrospective`とした。`original_label`欄に記した通り、『モアイ』自体はラパ・ヌイ語で
当事者が使う語だが、これは個々の像を指す名称であって、西洋の-ismのような『運動』を宣言する語では
ない。単一の担い手・工房・血縁による継承ではなく、ラパ・ヌイ社会が数百年かけて生み出した慣習的な
造形実践を、後代の研究が一つの括りとしてまとめたものである。

## 時間

年代づけには資料間の幅がある。英語版Wikipedia「Hoa Hakananai'a」の項はこう記す（原文引用）。

> No Easter Island statues have been scientifically dated.

「moai」の項は制作期間全体を紀元1000年頃から17世紀後半までとする。UNESCOは文化の現れを「11世紀から17世紀」と記し
（機関資料）、`start`・`end`はこれに合わせた。この幅の広さと個別像の年代不確実性、日本語要旨との
1世紀のずれを`time.display`に残した。

## ロンドンでの収蔵

代表的な個別像「[ホア・ハカナナイア](https://en.wikipedia.org/wiki/Hoa_Hakananai%27a)」
（1000〜1200年頃と推定）は、1868年に英国艦船HMSトパーズの乗組員がオロンゴから持ち去り、
ヴィクトリア女王の意向により1869年に大英博物館へ収蔵された。これに基づき`relations`へ
`diffused_to place/london`を張り、oceania起源からeurope-westへの接続を記録した。

## 未着手

- 個別の像（ホア・ハカナナイアなど）を work エンティティとして立てるかどうか
- UNESCO世界遺産登録年（1995年）の一次資料での確認（取得したページ本文に登録年が見当たらなかった）
- ホア・ハカナナイアの大英博物館収蔵の一次資料（大英博物館サイトは取得が403で、`diffused_to`の根拠はWikipediaのまま）
- 年代測定・社会変動（17世紀後半の終期）の学術論文への到達
