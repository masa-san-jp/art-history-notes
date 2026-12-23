---
id: movement/bamum-art
uri: urn:ahn:movement/bamum-art
type: movement
kind: period-style
label_ja: バムン美術
label_en: Bamum Art
authority:
  wikidata: null
  aat: null
  ulan: null
  tgn: null
  ndl: null
  jpsearch: null
  none_reason: "『バムン美術』全体を指すWikidata項目は検索で特定できなかった。代表作『マンドゥ・
    イェヌ』王座の項目、バムン王国自体の項目は別途sourcesに記載した"
time:
  start: "1887~"
  end: "1933"
  display: "王イブラヒム・ンジョヤの治世（資料により1887年・1889年・1890年と幅がある）から、
    1933年の同王の死去までを、美術の隆盛期として扱う。フンバン王宮の建設は1917年"
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: "Bamum art"
  note: "民族名『バムン（Bamum）』を冠した括りは後代の美術史・民族誌記述による呼称。当事者が
    自らの制作を『バムン美術』という運動名で名乗った記録は無い"
claims:
  - {field: time, source: "https://www.smb.museum/en/museums-institutions/ethnologisches-museum/collection-research/focus-on-collection-holdings/mandu-yenu-the-royal-throne-of-bamum/", certainty: scholarly}
  - {field: originated_in, source: "https://www.smb.museum/en/museums-institutions/ethnologisches-museum/collection-research/focus-on-collection-holdings/mandu-yenu-the-royal-throne-of-bamum/", certainty: scholarly}
  - {field: kind, source: "https://www.smb.museum/en/museums-institutions/ethnologisches-museum/collection-research/focus-on-collection-holdings/mandu-yenu-the-royal-throne-of-bamum/", certainty: scholarly}
evidence: []
space:
  - {role: originated_in, target: place/foumban}
relations:
  - {type: diffused_to, target: place/berlin, certainty: scholarly, source: "https://www.smb.museum/en/museums-institutions/ethnologisches-museum/collection-research/focus-on-collection-holdings/mandu-yenu-the-royal-throne-of-bamum/"}
sources:
  - url: "https://www.wikidata.org/wiki/Q1629505"
    kind: authority
    note: "Kingdom of Bamum（バムン王国）の項目"
  - url: "https://en.wikipedia.org/wiki/Kingdom_of_Bamum"
    kind: reference
    note: "『Kingdom of Bamum』の項。王ンジョヤ（在位ca.1887-1933年）が学校を設立し、絵文字を
      発明し、美術を庇護したと記す"
  - url: "https://en.wikipedia.org/wiki/Foumban_Royal_Palace"
    kind: reference
    note: "『Foumban Royal Palace』の項。宮殿の建設を1917年とし、王朝を1394年から現在までとする"
  - url: "https://www.smb.museum/en/museums-institutions/ethnologisches-museum/collection-research/focus-on-collection-holdings/mandu-yenu-the-royal-throne-of-bamum/"
    kind: institutional
    note: "ベルリン民族学博物館の公式ページ。王座『マンドゥ・イェヌ』の複製が1908年、ンジョヤ王から
      ドイツ皇帝ヴィルヘルム2世へ贈られ、現在同館所蔵であること、玉座がヨーロッパ産ガラスビーズと
      インド洋産の子安貝で装飾されていることを記す。ンジョヤ王の治世を ca. 1887–1933、王国を
      カメルーン・グラスフィールズ（Cameroon Grasslands）にあり「19世紀最後の3分の1以降の豪華な宮廷
      美術」で知られるとし、複製が首都フンバン（Foumban）に残ったと記す（2026-12-24に取得し本文を確認）"
status: verified
updated: 2026-12-24
---

# バムン美術 / Bamum Art

## 定義と範囲

英語版Wikipedia「[Kingdom of Bamum](https://en.wikipedia.org/wiki/Kingdom_of_Bamum)」はこう記す
（二次情報、原文引用）。

> Njoya (reigned 1890–1923), the best known of the Bamum kings, established schools, invented a
> system of pictographic writing, and patronized the arts.

王イブラヒム・ンジョヤ（在位年は資料により1887・1889・1890年と幅がある、1933年没）の庇護のもと、
ビーズ細工・木彫・象牙彫刻・金属工芸が花開いた。代表作が王座「マンドゥ・イェヌ（Mandu Yenu）」で、
ヨーロッパ産のガラスビーズとインド洋産の子安貝で全体が装飾され、双頭の蛇や大地の蜘蛛などバムン王権を
象徴する意匠が彫られている（ベルリン民族学博物館、機関資料）。

## kind の判定

`period-style` とした。バムン王朝自体は1394年に遡るとされるが、美術の隆盛はンジョヤ王一代の
庇護によるところが大きく、単一の血縁的な工房継承というより、王の庇護のもとで複数の専門職人
（ビーズ職人、木彫師、金属職人）が制作し続けた時代の枠として扱った。

## ベルリン・パリでの収蔵

1908年、ンジョヤ王は隣国ンソ王国への共同遠征の後、王座をドイツ皇帝ヴィルヘルム2世へ贈った。
現在この王座はベルリンの民族学博物館が所蔵し、複製は首都フンバンに残った（同館公式ページ、2026-12-24に本文を確認）。
これに基づき`relations`へ`diffused_to`を`place/berlin`に張り、africa-sub起源からeurope-westへの接続を記録した。
以前記していたパリのケ・ブランリー美術館の玉座は、同館ページの本文にその記述が無く、他の一次・機関資料にも
届いていないため、`place/paris`への関係を外した。

## 時間・空間・kind の根拠

ベルリン民族学博物館の同ページ（機関資料、2026-12-24取得）は、バムン王国を「カメルーン・グラスフィールズにあり、
19世紀最後の3分の1以降の豪華な宮廷美術（opulent, courtly art）で知られる」とし、ンジョヤ王の治世を
ca. 1887–1933と記す。`time`は治世の幅、`originated_in`は王都フンバン、`kind: period-style`は
王の庇護下の宮廷美術という枠をこれで確かめた。

## 未着手

- パリのケ・ブランリー美術館が所蔵するバムンの玉座の一次・機関資料での確認（今回は同館ページに届かず未確認）

- 王イブラヒム・ンジョヤを person エンティティとして立てるかどうか
- 王座「マンドゥ・イェヌ」を work エンティティとして立てるかどうか
- ンジョヤの治世開始年（1887・1889・1890年）の食い違いの一次資料での解消
- バムン文字（Shümom）を concept として立てるかどうか（本項は視覚美術に絞り、文字体系は
  範囲外とした）
