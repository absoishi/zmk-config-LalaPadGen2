# LalaPad Gen2 ZMK 設定

## 使用環境
- macOS、US 配列
- 右手側が central

## 書き込む側
| 変更内容 | 書き込む側 |
| --- | --- |
| キーマップ、スクロール、カーソル速度 | 右手側のみ |
| `lalapadgen2_left.conf` / `lalapadgen2_right.conf` | 左右とも |

- `lalapadgen2_left.conf` と `lalapadgen2_right.conf` は、それぞれの側のトラックパッドに効く。両方を同じ値に保つ。
- BT の再ペアリングが必要なのは、HID の定義が変わる設定を変更したときだけ。

## スクロールとカーソル
- 速度は `config/boards/shields/lalapadgen2/lalapadgen2.dtsi` 冒頭の `TP_*` で調整する。
- `CONFIG_ZMK_POINTING_SMOOTH_SCROLLING` は `n` のままにする。macOS では ZMK v0.3.0 の端数処理の不具合で、低速スクロールが過大に増幅されるため。
- スクロールの感触は Mac Mouse Fix の併用が前提。方向の反転はファームウェア側で行い、アプリ側の反転はオフにする。

## ジェスチャ
`config/lalapadgen2.keymap` の各レイヤーの最終行はジェスチャ用。片側5個の並びは次のとおり(指を動かす向き)。

1. 左→右(`POS_TP_LEFT_*`)
2. 右→左(`POS_TP_RIGHT_*`)
3. 上
4. 下
5. ピンチ

`POS_TP_LEFT` は名前と逆に見えるが、左→右の動きで発火する。

## 5方向スイッチ
`config/lalapadgen2.keymap` の各レイヤーの5行目は5方向スイッチ用(左5個、右5個)。並び順は左右で異なる。

- 左: 中央、右、下、左、上
- 右: 上、左、下、右、中央

## キー配置の方針
- 英数 / かなの切り替えは、Mac 側のアプリが左右の Cmd の単押しで行う。そのため左は `LGUI`、右は `RGUI` とし、長押し判定のキー(`&mt` など)にしない。
- BS と Enter は、誤爆を防ぐため左右の手に分けている。
