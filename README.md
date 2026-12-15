# SiT2001B Interposer for SiTime TimeMachine II

SiTime TimeMachine II プログラマで **SiT2001B (SOT23-5, 5ピン)** を書き込むための DIP14 インターポーザ基板です。秋月電子の **SOT-23 ICテストソケット (Wells 499-P44-20相当)** を実装し、TimeMachine II の DIP ソケットに挿して使います。

A DIP14 interposer board for programming **SiT2001B MEMS oscillators (SOT23-5, 5-pin)** with the SiTime TimeMachine II programmer. It carries an SOT-23 ZIF test socket (Akizuki 114131, Wells 499-P44-20 class) and plugs into the DIP socket of the TimeMachine II SOT23-5 socket card.

![board](docs/board_top.png)

## 設計概要 / Design summary

- 基板: 15.4 × 29.5 mm、2層。Pin1 ノッチ (r1.0 半円) を DIP1 側辺中央。1ソケット = 1基板 (面付けなし)
- DIP14 列間 7.62 mm。TimeMachine II の SOT23-5 ソケットカード (DIP6 アダプタ互換) のピン配置に合わせています
- 実装部品は DIP14 ピンヘッダ、ZIFソケット、デカップリング2個のみ
- Board: 15.4 × 29.5 mm, 2 layers. Pin-1 notch (r1.0 semicircle) centered on the DIP1 edge. One socket per board (no panelization).
- DIP14 row spacing 7.62 mm, matched to the pinout of the TimeMachine II SOT23-5 socket card (DIP6-adapter compatible).
- Only implemented parts: DIP14 pin header, ZIF socket, and two decoupling capacitors.

## ピンアサイン (SiT2001B TOP-VIEW 基準) / Pin assignment (SiT2001B TOP-VIEW)

| DIP14 | 機能 | SiT2001B pin (SOT23-5) |
|-------|------|------------------------|
| 1  | OE/ST (本個体は -S1 = ST: 周波数 Programming トリガ) | 3 |
| 4  | ダミーピン (未接続) | — |
| 7  | GND | 1 |
| 8  | OUT | 5 |
| 11 | ダミーピン (未接続) | — |
| 14 | VDD | 4 |

- SiT2001B pin2 = NC (開放) / SiT2001B pin 2 = NC (left open)
- デカップリング: C1 (0.1 µF) + C2 (4700 pF) を VDD-GND 直近に並列。GND は表裏ベタ / Decoupling: C1 (0.1 µF) + C2 (4700 pF) in parallel, close to VDD-GND. Solid GND planes on both layers.

## 必要部品 (BOM) / Bill of materials

| Ref | 部品 | 仕様 / 入手先 |
|-----|------|--------------|
| U1 | SOT-23 ICテストソケット (ZIF) | [秋月電子 114131](https://akizukidenshi.com/catalog/g/g114131/) (Wells 499-P44-20) |
| — | DUT: SiT2001B 書き込み用ブランク | [秋月電子 113512](https://akizukidenshi.com/catalog/g/g113512/) (SiT2001BI-S1) |
| J1 | 細ピンヘッダ (□0.5角) | 秋月電子 104396 を 2-3-2 に分割 (太角0.64はソケットに不合致・厳禁) |
| C1 | セラミックコンデンサ 0.1 µF | 3216 (1206) 級 SMD |
| C2 | セラミックコンデンサ 4700 pF | 3216 (1206) 級 SMD |

- U1: SOT-23 ZIF IC test socket — Akizuki #114131 (Wells 499-P44-20). DUT blank: Akizuki #113512 (SiT2001BI-S1).
- J1: thin pin header (0.5 mm square post), Akizuki #104396 broken to 2-3-2. The 0.64 mm square post type does NOT fit the socket — strictly avoid.

## 使い方 / Usage

1. TimeMachine II の SOT23-5 ソケットカードの DIP ソケットに本インターポーザを挿す
2. ZIFソケットのレバーを全開 → SiT2001B を接点に合わせて設置 → レバーを閉じる
3. TimeMachine II ソフトで周波数/電圧を設定し書き込み
4. 検証時は OUT (DIP8) と GND (DIP7) を周波数カウンタで確認

1. Plug the interposer into the DIP socket of the TimeMachine II SOT23-5 socket card.
2. Open the ZIF lever fully, place the SiT2001B aligned to the contacts, close the lever.
3. Set frequency/voltage in the TimeMachine II software and program.
4. To verify, measure OUT (DIP8) vs GND (DIP7) with a frequency counter.

## ファイル構成 / Files

- `mks3120_typeB_v114.kicad_pcb` — タイプB (ZIF実装版) 最新基板。KiCad 10 形式 / latest Type-B (ZIF) board, KiCad 10 format
- `mks3120_typeB_v114.kicad_pro` / `.kicad_prl` — プロジェクト / ビュー設定 / project / view settings

## 基板発注メモ / Fabrication notes

- 2層・HASL / 2 layers, HASL finish.
- DRC の `pth_inside_courtyard` エラー (J1 の PTH がソケットフットプリントの courtyard 内に入る) は、インターポーザの重なり構造上のもので設計通り。ルール除外で扱ってください / The `pth_inside_courtyard` DRC error (J1 PTH inside the socket footprint courtyard) is expected by design due to the interposer stacking structure — exclude the rule.

## バージョン履歴 / Version history

- v100–v102: ピンアサイン実測確定、1ソケット1基板構成に / pin assignment measured and finalized; one-socket-per-board layout
- v113: SiT2001B ピンアサインを TOP-VIEW 基準に統一。5ピンDUT×6接点ソケットの落とし穴を是正 (OUT → ZIF 6番ポジション) / pin assignment unified to TOP-VIEW reference; fixed the 5-pin-DUT-on-6-contact socket pitfall (OUT routed to ZIF position 6)
- v114: 最終版 (給電・引き回り整備) / final version (power feed and routing cleanup)
