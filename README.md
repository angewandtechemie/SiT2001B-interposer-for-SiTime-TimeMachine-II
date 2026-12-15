# SiT2001B Interposer for SiTime TimeMachine II

[日本語](README.md) | [English](README.en.md)

SiTime TimeMachine II プログラマで **SiT2001B (SOT23-5, 5ピン)** を書き込むための DIP14 インターポーザ基板です。SOT23-5用のドーターボードSiT6165D / SiT6165DK が生産終了・入手不可（Nov. 2026確認）となったことへの対応です。秋月電子の **SOT-23 ICテストソケット (Wells 499-P44-20相当)** を用い、現行版TimeMachine II（SiT6100DK） の DIP ソケットに取り付けて使います。
![board](docs/board_top.png)

## 設計概要

- 基板: 15.4 × 29.5 mm、2層
- DIP14 列間 7.62 mm。TimeMachine II の SOT23-5 ソケットカードのピン配置に合わせています
- 実装部品は DIP14 ピンヘッダ、ZIFソケット、デカップリングキャパシタ2個のみ

## ピンアサイン (SiT2001B TOP-VIEW 基準)

| DIP14 | 機能 | SiT2001B pin (SOT23-5) |
|-------|------|------------------------|
| 1  | OE/ST (本個体は -S1 = ST: 周波数 Programming トリガ) | 3 |
| 4  | ダミーピン (未接続) | — |
| 7  | GND | 1 |
| 8  | OUT | 5 |
| 11 | ダミーピン (未接続) | — |
| 14 | VDD | 4 |

- デカップリング: C1 (0.1 µF) + C2 (4700 pF) 

## 必要部品 (BOM)

| Ref | 部品 | 仕様 / 入手先 |
|-----|------|--------------|
| U1 | SOT-23 ICテストソケット (ZIF) | [秋月電子 114131](https://akizukidenshi.com/catalog/g/g114131/) (Wells 499-P44-20) |
| — | DUT: SiT2001B 書き込み用ブランク | [秋月電子 113512](https://akizukidenshi.com/catalog/g/g113512/) (SiT2001BI-S1) |
| J1 | 細ピンヘッダ (□0.5角) | 秋月電子 104396 を分割 (通常の角0.64はソケットが壊れます。) |
| C1 | セラミックコンデンサ 0.1 µF C0G| 3216M-2012M SMD |
| C2 | セラミックコンデンサ 4700 pF C0G| 3216M-2012M SMD |

## 使い方

1. TimeMachine II の SOT23-5 ソケットカードの DIP ソケットに本インターポーザを挿す
2. ZIFソケットのレバーを全開 → SiT2001B を接点に合わせて設置
3. TimeMachine II ソフトで周波数/電圧を設定し書き込み

## ファイル構成

- `mks3120_typeB_v114.kicad_pcb` — タイプB (ZIF実装版) 最新基板。KiCad 10 形式
- `mks3120_typeB_v114.kicad_pro` / `.kicad_prl` — プロジェクト / ビュー設定

## 基板発注メモ

- 2層・HASL
- DRC の `pth_inside_courtyard` エラー (J1 の PTH がソケットフットプリントの courtyard 内に入る) は、インターポーザの重なり構造上のもので設計通り。ルール除外で扱ってください

## バージョン履歴

- v100–v102: ピンアサイン実測確定、1ソケット1基板構成に
- v113: SiT2001B ピンアサインを TOP-VIEW 基準に統一。5ピンDUT×6接点ソケットの落とし穴を是正 (OUT → ZIF 6番ポジション)
- v114: 最終版 (給電・引き回り整備)
