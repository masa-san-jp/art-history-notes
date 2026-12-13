---
id: movement/suzani
uri: urn:ahn:movement/suzani
type: movement
kind: retrospective
label_ja: スザニ
label_en: Suzani
authority:
  wikidata: Q1432446
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: null
time:
  start: "17XX"
  end: "20XX"
  display: "クリーブランド美術館はブハラ産のスザニを1700年代（1940.598）、c.1800（1918.22）、1800〜1850年（2016.89）と
    記録し、メトロポリタン美術館はブハラ・ウズベキスタン産のコレクションを16〜20世紀に及ぶと記す。
    機関資料の作例が確かめられる範囲として始期を18世紀（17XX）、終期を20世紀（20XX）とした。
    英語版Wikipediaの『確認できる最古は18世紀末〜19世紀初頭』（178X）は機関資料の1700年代の幅に収まるが
    年代の絞り込みは採らず、15世紀のクラビホの記録（刺繍の先行例）も機関資料では確かめていないため範囲に入れなかった"
naming:
  self_identified: true
  named_by: null
  named_when: null
  original_label: "سوزن (suzan)"
  note: "『スザニ』はペルシア語で『針』を意味する語に由来し、当事者（中央アジアの女性刺繍職人）が
    自らの制作物を指して用いる語である"
claims:
  - {field: time, source: "https://clevelandart.org/art/1940.598", certainty: scholarly}
  - {field: originated_in, source: "https://clevelandart.org/art/1940.598", certainty: scholarly}
  - {field: kind, source: "https://clevelandart.org/art/2016.89", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/bukhara}
relations:
  - {type: diffused_to, target: place/new-york-city, certainty: scholarly, source: "https://www.metmuseum.org/art/collection/search/698681"}
sources:
  - url: "https://www.wikidata.org/wiki/Q1432446"
    kind: authority
  - url: "https://en.wikipedia.org/wiki/Suzani_(textile)"
    kind: reference
    note: "『Suzani (textile)』の項。タジキスタン・ウズベキスタン・アフガニスタンなど中央アジアで
      作られる刺繍textileとし、現存最古の作例が18世紀末〜19世紀初頭に限られると記す。ブハラ・
      サマルカンド・タシケントなど複数の地域様式があると記す"
  - url: "https://www.metmuseum.org/art/collection/search/698681"
    kind: institutional
    note: "メトロポリタン美術館収蔵のスザニ。同館は花嫁の持参品としての位置づけ、専門の下絵師
      （kalamkesh）が図案を描き、花嫁の女性親族が刺繍する分業制作の過程を記す。同館のブハラ・
      ウズベキスタン産スザニのコレクションは16〜20世紀に及ぶと記す"
  - url: "https://clevelandart.org/art/1940.598"
    kind: institutional
    note: "クリーブランド美術館（CC0公開API）の『Suzani: Divan Cover』（1940.598）。年代は1700s、文化・産地は『Uzbekistan, Bukhara』とする。2026-12-09にopenaccess-api.clevelandart.orgで取得"
  - url: "https://clevelandart.org/art/2016.89"
    kind: institutional
    note: "同館『Suzani with floral sprays』（2016.89、1800〜1850年、シャフリサブス）。解説は、スザニがペルシア語・タジク語で針を意味するsuzanに由来し、母と娘が刺繍して婚礼の場で飾った嫁入り道具だったと記す。2026-12-09にopenaccess-api.clevelandart.orgで取得"
status: verified
updated: 2026-12-14
---

# スザニ / Suzani

## 定義と範囲

英語版Wikipedia「[Suzani (textile)](https://en.wikipedia.org/wiki/Suzani_(textile))」は
こう記す（二次情報、原文引用）。

> Suzani is a type of embroidered and decorative tribal textile made in Tajikistan, Uzbekistan,
> Afghanistan and other Central Asian countries.

『スザニ』はペルシア語で「針」を意味する語に由来する。花嫁の持参品として重要な役割を持ち、
専門の下絵師（kalamkesh）が綿布数枚に図案を描き、花嫁の女性親族がそれぞれ刺繍した後に縫い合わせる
という分業で作られた（メトロポリタン美術館、機関資料）。

刺繍の伝統自体は古く、15世紀にカスティーリャの使節ルイ・ゴンサレス・デ・クラビホがティムール朝の
宮廷でこれに先行する刺繍を記録しているが、現存する作例は繊細さゆえに極めて少なく、確認できる
最古のものは18世紀末〜19世紀初頭に限られる（同項）。ブハラ（[place/bukhara](../places/bukhara.md)）・
ホジェンド・ヌラタ・サマルカンド・シャフリサブス・タシケントなど地域ごとに様式が異なるとされる。

## kind の判定

`retrospective`とした。「スザニ」という語自体は当事者由来（`self_identified: true`）だが、
これを一つの美術movementとして束ねたのは後代の美術史・工芸史記述である。地域ごとに様式は
異なるが単一の系譜・工房ではなく、複数の地域・複数世代の女性刺繍職人による分業的な制作様式を
束ねた括りである。

## ニューヨークでの収蔵

メトロポリタン美術館は16〜20世紀にわたるブハラ・ウズベキスタン産スザニのコレクションを持つ。
これに基づき`relations`へ`diffused_to place/new-york-city`を張り、asia-central起源から
americas-northへの接続を記録した。

## クリーブランド美術館の記録（2026-12-09）

同館のCC0公開APIで、1700sの《Suzani: Divan Cover》（1940.598、ブハラ）、c.1800の1918.22（ブハラ）、
1800〜1850年の2016.89（シャフリサブス）を確認した。2016.89の解説は、名がペルシア語・タジク語の
suzan（針）に由来し、母娘が刺繍した嫁入り道具だったと記す。これで `originated_in`（ブハラ）と
呼称の来歴は機関資料で確かめた。
2026-12-14、`time.start`を機関資料の「1700s」に合わせて`17XX`へ改め（旧`178X`は機関資料で確かめられない絞り込みだった）、
終期をメトロポリタン美術館の16〜20世紀の記述（sourcesの注記による。2026-12-14は同館ページを再取得していない）により`20XX`とした。`kind: retrospective`は、同館2016.89の解説が、
名の語源（suzan＝針）と母娘による嫁入り道具という制作・用途を述べ、複数の地域（ブハラ、シャフリサブス）の
作例を同じ語で括っていることに基づく判断である。この括りを後代の美術史が付けたと直接述べる資料は無く、
上の判定は括りの実態（単一の工房・系譜ではなく、複数地域・世代の分業的な制作）からの判断として残す。
**未確認**: 15世紀のクラビホの記録以降、18世紀までの間の作例。

## 未着手

- 地域ごとの様式差（ブハラ・サマルカンド・タシケントなど）を個別のmovementとして分けるべきか
  どうか
- ルーヴル美術館・大英博物館所蔵作例の一次資料での確認
- 15世紀のクラビホの記録と18世紀末以降の現存作例との間の空白期間の一次資料での確認
