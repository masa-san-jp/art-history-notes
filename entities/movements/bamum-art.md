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
    note: "ベルリン民族学博物館の公式ページ（2026-12-11取得）。バムン王国をカメルーン草原地帯にあり
      19世紀最後の3分の1以来の華やかな宮廷美術で知られるとし、王座『マンドゥ・イェヌ』を
      ヨーロッパ産ガラスビーズとインド洋産の子安貝で飾られた代表例とする。ンジョヤ王（在位ca.1887-1933）が
      1908年に原作の王座をドイツ皇帝ヴィルヘルム2世へ贈り、複製は首都フンバンに残したと記す"
status: verified
updated: 2026-12-11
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
象徴する意匠が彫られている（ベルリン民族学博物館、機関資料）。同館の公式ページは、バムン王国を
「19世紀最後の3分の1以来の華やかな宮廷美術で知られる」とし、ンジョヤ王の在位を ca.1887–1933 と
記す（2026-12-11取得）。

## kind の判定

`period-style` とした。ベルリン民族学博物館は、この美術を王国の宮廷美術として19世紀最後の3分の1以来の
ものと述べており、王国・治世に紐づく造形という判定と合う。バムン王朝自体は1394年に遡るとされるが、美術の隆盛はンジョヤ王一代の
庇護によるところが大きく、単一の血縁的な工房継承というより、王の庇護のもとで複数の専門職人
（ビーズ職人、木彫師、金属職人）が制作し続けた時代の枠として扱った。

## ベルリン・パリでの収蔵

1908年、ンジョヤ王は隣国ンソ王国への共同遠征の後、王座の原作をドイツ皇帝ヴィルヘルム2世へ贈り、
複製を首都フンバンに残した（ベルリン民族学博物館、機関資料）。原作は現在ベルリンの民族学博物館が
所蔵する。これに基づき`relations`へ`diffused_to place/berlin`を張り、africa-sub起源からeurope-west
への接続を記録した。同館はこの贈与が植民地支配下の不均衡な力関係のもとで行われたことを問題として
挙げている。なお以前の版にあった、パリのケ・ブランリー美術館が別の王座を所蔵するという記述と
`diffused_to place/paris` は、同館のこのページに記載が無く出典を確認できなかったため外した。

## 未着手

- パリ（ケ・ブランリー美術館）のバムン王座の所蔵を、同館の公式記録で確かめ、確かめられれば `diffused_to place/paris` を戻す
- 王イブラヒム・ンジョヤを person エンティティとして立てるかどうか
- 王座「マンドゥ・イェヌ」を work エンティティとして立てるかどうか
- ンジョヤの治世開始年（1887・1889・1890年）の食い違いの一次資料での解消
- バムン文字（Shümom）を concept として立てるかどうか（本項は視覚美術に絞り、文字体系は
  範囲外とした）
