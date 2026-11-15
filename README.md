# Zephpad（ゼフパッド）

AIツールへの入力や承認操作を簡単にすることを主目的とした、自作の左手用マクロパッドです。定型文の入力や、AIが提案した処理の承認・拒否など、繰り返し行う操作を手元のキーで実行できることを目指しています。

4個のキースイッチとロータリーエンコーダを備え、Seeed Studio XIAOを使用しています。XIAO nRF52840向けのZephyrファームウェアを `software/zephpad/` に保存しています。

ケースはあくまで試作品です。  


![試作ケース・キーキャップ・ノブを取り付けた外観](hardware/images/04_prototype_case_keycaps_front.jpg)

![試作ケースの背面・USB端子側](hardware/images/05_prototype_case_keycaps_back.jpg)

## 確認できていること

- 4個のキースイッチ入力、ロータリーエンコーダの読み取り、インジケータLEDの点灯。
- XIAO nRF52840で、LiPoバッテリー駆動によるBLEキーボードとしての文字入力。
- ピンヘッダー接続でXIAO nRF52840とXIAO RP2040を差し替え、同じArduinoソースコードを各ボード向けにビルドしてUSBキーボードとして動作。
- バッテリープラス端子のはんだ付け、および試作ケースの組み付け。

## ファームウェア

ソースは `software/zephpad/` にあります。接続中・未接続とも無操作5分でSystem OFFし、SW4で復帰します。キー保持中とBLE接続後の暗号化・HID通知準備中はOFFしません。操作や接続状態の変化でタイマーを数え直します。Zephyr 4.4.1／Zephyr SDK v1.0.1でビルドと実機動作を確認済み。

## ハードウェア

専用の試作プリント基板に、XIAO、キースイッチ4個、ロータリーエンコーダ、LEDと電流制限抵抗を実装しています。nRF52840を使う構成ではLiPoバッテリーを接続して動作を確認しています。

![試作プリント基板の表裏](hardware/images/01_prototype_pcb_front_back.jpg)

![実装基板の表面](hardware/images/02_assembled_pcb_front.jpg)

![実装基板の裏面とバッテリー](hardware/images/03_assembled_pcb_back.jpg)

### 部品表

数量はすべてzephpad 1台分です。

| 部品名 | 基板上の記号 | メーカー・型番／仕様 | 数量 | 参考購入先 |
| --- | --- | --- | ---: | --- |
| マイコンボード | U1 | Seeed Studio **XIAO nRF52840** | 1個 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g117341/) |
| キースイッチ | SW1～SW4 | Kailh **Super Speed Silver**（Cherry MX互換・銀軸・リニア） | 4個 | [遊舎工房](https://shop.yushakobo.jp/products/4280?variant=43583544262887) |
| ロータリーエンコーダ | RE1 | アルプスアルパイン **EC12E24404A6** | 1個 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g129600/) |
| LED | D1 | OptoSupply **OSG8HA3Z74A**（黄緑）、φ3 mm | 1個 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g111637/) |
| LED電流制限抵抗 | R1 | FAITHFUL LINK **CF25J1KB**／炭素皮膜抵抗・1 kΩ・1/4 W・±5% | 1本 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g125102/) |
| 電池用コネクタ | J1 | JST（日本圧着端子製造） **S2B-PH-K-S(LF)(SN)** | 1個 | [秋月電子通商](https://akizukidenshi.com/catalog/g/g112633/) |
| リチウムポリマ電池 | —（J1に接続） | DATA POWER **DTP401525(PHR2)**／3.7 V・110 mAh | 1個 | [マルツオンライン](https://www.marutsu.co.jp/pc/i/836348/) |

## 組み立ての概要と注意点

1. 基板に各部品とXIAOをはんだ付けします。
2. nRF52840でバッテリーを使用する場合は、基板裏側の大径スルーホールからXIAO裏面のBAT＋端子を接続します。
3. USBとバッテリーを外した状態で、TP1(BAT＋)とTP2(GND)の短絡がないことを確認します。

ハンダ付けの際に、ピンヘッダーでXiaoを固定すると位置が決めやすいです。(ズレが小さくできる)

![XIAOの取り付け・はんだ付け作業](hardware/images/06_xiao_soldering.jpg)

| BAT＋のはんだ付け前 | BAT＋のはんだ付け後 |
| --- | --- |
| ![はんだ付け前](hardware/images/07_battery_positive_before_soldering.jpg) | ![はんだ付け後](hardware/images/08_battery_positive_after_soldering.jpg) |

### はんだ付け後の短絡チェック

XIAOのはんだ付け後、USBとバッテリーを接続する前に、TP1（VBAT）とTP2（GND）が短絡していないことをテスターで確認します。

![TP1（VBAT）とTP2（GND）の位置](hardware/images/11_tp1_tp2_short_check_after_xiao_soldering.jpg)

### XIAOの差し替え

ピンヘッダー接続の試作では、RP2040に差し替えてUSBキーボードとして動作を確認しています。

![XIAO RP2040を取り付けた試作基板](hardware/images/09_xiao_rp2040_usb_keyboard.jpg)

XIAO nRF52840とRP2040では、裏面のバッテリープラス端子を共用できません。Xiao RP2040を付けた場合は、有線USBキーボードのみの動作になります。

![XIAO nRF52840とRP2040の裏面端子比較](hardware/images/10_xiao_battery_positive_incompatibility.jpg)

## 設計データ

KiCadプロジェクトは `hardware/kicad/zephpad/zephpad.kicad_pro` に配置します。

KiCanvasで設計データをブラウザから閲覧できます。

- [回路図をブラウザで見る](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2Fsuzan-works%2Fzephpad%2Fblob%2Fmain%2Fhardware%2Fkicad%2Fzephpad%2Fzephpad.kicad_sch)
- [基板設計ファイルをブラウザで見る](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2Fsuzan-works%2Fzephpad%2Fblob%2Fmain%2Fhardware%2Fkicad%2Fzephpad%2Fzephpad.kicad_pcb)

本資料は開発途中の試作記録です。バッテリー周りの安全性評価と、公開・配布に向けた条件の整理は完了していません。

## ライセンス

本リポジトリは [MIT License](LICENSE) で公開しています。
