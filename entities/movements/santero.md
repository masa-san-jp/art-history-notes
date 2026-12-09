---
id: movement/santero
uri: urn:ahn:movement/santero
type: movement
kind: period-style
label_ja: サンテロ
label_en: Santero (New Mexican santos tradition)
authority:
  wikidata: null
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: "『santero』のWikidata項目（Q35293314）は本文中でメキシコの地名を指すとの
    注記があり、ニューメキシコの聖人像制作の伝統そのものを指す項目ではないため採用しなかった。
    代表的な担い手『ラグーナ・サンテロ』個人の項目（Q30213495）はsourcesに別途記載した"
time:
  start: "175X"
  end: ".."
  display: "第一世代のサンテロは約1750〜1790年に活動したとされる。代表的な匿名画家『ラグーナ・
    サンテロ』の活動期は1795〜1810年（資料により1796〜1808年）。1821年のサンタフェ・
    トレイル開通で安価な量産版画が流入し、伝統的なサンテロは廃業に追い込まれたとされるが、
    20世紀に民芸復興運動の中で再興され、現在も継続する（ニコラス・エレーラら現代のサンテロ）"
naming:
  self_identified: true
  named_by: null
  named_when: null
  original_label: "santero"
  note: "『サンテロ（聖人を作る者）』はスペイン語で担い手自身が用いる職業名であり、当事者由来の
    語である。ただし個々の匿名の担い手を『ラグーナ・サンテロ』のように様式・作例のまとまりで
    後代の研究者が名指した例が多く、個人名の特定できない担い手が多数を占める"
claims:
  - {field: time, source: "https://tesoros.nmhistorymuseum.org/heritage-more-text.html", certainty: scholarly}
  - {field: originated_in, source: "https://tesoros.nmhistorymuseum.org/heritage-more-text.html", certainty: scholarly}
  - {field: kind, source: "https://tesoros.nmhistorymuseum.org/heritage-more-text.html", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/new-mexico}
relations:
  - {type: influenced_by, target: movement/baroque, certainty: scholarly, source: "https://tesoros.nmhistorymuseum.org/heritage-more-text.html"}
sources:
  - url: "https://www.wikidata.org/wiki/Q30213495"
    kind: authority
    note: "代表的な匿名画家『ラグーナ・サンテロ』の項。活動期を1795-1810年とし、ラグーナ・
      プエブロの祭壇画に由来する後代の呼称であると記す"
  - url: "https://tesoros.nmhistorymuseum.org/heritage-more-text.html"
    kind: institutional
    note: "ニューメキシコ歴史博物館の展示『Treasures of Devotion』解説『Four Centuries of a
      Tradition』。第一世代のサンテロ（約1750-1790年活動）が南部ヌエバ・エスパーニャから移住したこと、
      1800年までに北部ニューメキシコの村々で『古典期』が始まったこと、聖人像が教会・家庭・モラーダの
      ために作られたこと、1920年代にサンタフェで復興が始まったことを記す"
  - url: "https://tesoros.nmhistorymuseum.org/tesoros-lightbox/more-text-laguna-santero.html"
    kind: institutional
    note: "同展示の『Laguna Santero』解説。活動期を1795-1810年とし、ラグーナ・プエブロの
      サン・ホセ・デ・グラシア教会の祭壇画に由来する呼称であること、サンタフェのサン・ミゲル、
      アコマのサン・エステバンなどの祭壇画が帰属されることを記す"
  - url: "https://en.wikipedia.org/wiki/Santos_(art)"
    kind: reference
    note: "『Santos』の項。レタブロ（板絵）とブルト（彫像）の技法区分を記す"
status: verified
updated: 2026-12-07
---

# サンテロ / Santero

## 定義と範囲

サンテロ（santero、「聖人を作る者」）は、スペイン領・メキシコ領時代のニューメキシコで、カトリックの
聖人像（サントス）を制作した担い手を指す。作例はレタブロ（板絵）とブルト（彩色木彫像）の2形式に
分かれる。ニューメキシコ歴史博物館の展示解説はこう記す（機関資料、二次情報）。

> Following the re-colonization of New Mexico, Fray Andrés García, Bernardo Miera y Pacheco, and
> an artist known only as the Eighteenth-Century Novice were among the first generation of santeros
> (saint makers), active from about 1750-1790.

> Santos were made for use in churches, homes, and moradas.

代表的な担い手が、匿名のまま「ラグーナ・サンテロ」と呼ばれる画家で、[Wikidata Q30213495](https://www.wikidata.org/wiki/Q30213495)
と同館の解説は活動期を1795〜1810年とする。呼称はラグーナ・プエブロのサン・ホセ・デ・グラシア教会の
祭壇画に由来し、サンタフェのサン・ミゲル、アコマのサン・エステバンなどの祭壇画もこの画家に帰属される。

## kind の判定

`period-style` とした。単一の血縁・工房による継承ではなく、スペイン領・メキシコ領ニューメキシコ
という政体・時代の枠を通じて、複数の匿名・有名の担い手（ラグーナ・サンテロ、ペドロ・アントニオ・
フレスキース〈1749-1831年、ニューメキシコ生まれの最初のサンテロとされる〉ら）が教会の発注に
応じて制作し続けた点を、[ノヴゴロド派](novgorod-school-icon-painting.md)・
[モスクワ派](moscow-school-icon-painting.md)・[ミナス・バロック](barroco-mineiro.md)・
[タルノヴォ画派](tarnovo-artistic-school.md)と同型の構造と見た。

## 時間

`start`は、ニューメキシコ歴史博物館の解説が第一世代のサンテロの活動期を約1750〜1790年とすることから
1750年代とした。1821年、サンタフェ・トレイルの開通により
安価な量産版画がニューメキシコへ流入し、伝統的なサンテロの仕事は失われたとされる。ただし
20世紀の民芸復興運動でこの伝統は再興され、ニコラス・エレーラら現代のサンテロが活動を続けている
ため、`end`は継続中（`..`）とした。

## 空間

`originated_in`はニューメキシコ（[place/new-mexico](../places/new-mexico.md)）。ニューメキシコ歴史博物館の
解説『Four Centuries of a Tradition』（機関資料、2026-12-07再取得）は、再植民後に約1750〜1790年に活動した
第一世代のサンテロを「南部ヌエバ・エスパーニャから移住した」者とし、1800年までに北部ニューメキシコの
村々で「古典期」が始まったと記す。州より細かい発生地は同解説に書かれておらず、[サンタフェ](../places/santa-fe.md)はラグーナ・
サンテロの帰属作（サン・ミゲル）の所在地と1920年代の復興の地として現れるだけである。そのため
発生地は州の単位にとどめた。**未確認**: 第一世代が最初に活動した町。

## 空間的接続の判定

ニューメキシコ歴史博物館の解説『Four Centuries of a Tradition』（機関資料、2026-11-17取得）はこう記す。

> Early New Mexican images of devotion reflected the same subjects and iconography as their
> Mexican colonial counterparts from Spanish traditions.

> Shifting from the original European and Mexican sources, artists created a local version of the
> baroque style by the late eighteenth century.

この記述に基づき、`influenced_by` を [バロック](baroque.md)（europe-west）に張った。17世紀に
フランシスコ会士がヨーロッパとメキシコから油彩画・版画・彫像を持ち込んだという記述が、
伝播経路の根拠である。「派生した」とまでは書いていないため `derives_from` ではなく
`influenced_by` とした。

## 未着手

- ラグーナ・サンテロ、ペドロ・アントニオ・フレスキースらを person エンティティとして立てるか
  どうか
- ラグーナ・アコマ両プエブロの祭壇画を work エンティティとして立てるかどうか
- 収蔵先への拡散（`diffused_to`）: 検索した範囲では、収蔵先はいずれも米国内の博物館
  （Museum of International Folk Art、Palace of the Governorsなど）で、域外への文書化された
  接続は見つけられなかった
- バロックとの関係の細部: 機関解説は「ヨーロッパとメキシコの原資料から離れ、18世紀末までに
  バロックの地方版を作った」と記すのみで、個々の作例とヨーロッパ・メキシコの原資料の
  対応（版画の種本など）は未確認
