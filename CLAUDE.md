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
- L1 + Y は Caps Word。次の1単語だけ大文字になり、英数字、`_`、BS、Delete 以外のキーで自動解除される。
- L1 の右手側の数字はテンキー扱いのため、押すと Caps Word が解除される。続けて数字を打つときは左手側の数字を使う。

## レイヤー4(ウィンドウ操作)
`&mo 4`(DEFAULT_LAYER 4行目の左2番目)を押している間だけ有効。BTT(BetterTouchTool)に設定済みのショートカット(⌃⌥ + キー)を送る。どちらかのキーを変えるときは、BTT とキーマップの両方を揃える。

| 送るキー | BTT の動作 |
| --- | --- |
| ⌃⌥1〜4 | Claude / ChatGPT / iTerm2 / Chrome を表示 |
| ⌃⌥5〜8 | 左27型 / 正面34型 / 右27型 / L字側40型へ移動して最大化 |
| ⌃⌥9 | 次のモニターに最大化 |
| ⌃⌥ + U I O / J K L / M , . | 画面内の配置。キーの位置が画面内の配置先を表す(K は最大化) |
| ⌃⌥ + Y / H / N / P / - | 左2/3、左1/3、中央1/3、右2/3、右1/3 |
| ⌃⌥⌘↓(Q の位置) | ディスプレイをスリープ(BTT の既存設定) |

## レイヤー表示の LED
`config/lalapadgen2.conf` の `CONFIG_RGBLED_WIDGET_LAYER_*_COLOR` で設定。レイヤーの LED は右手側だけが光る。`SHOW_LAYER_CHANGE`(点滅)と `SHOW_LAYER_COLORS`(色)は同時に有効にできない。

| レイヤー | 色 |
| --- | --- |
| 通常 | 消灯 |
| L1 | 青 |
| L2 | 赤 |
| L1 + L2(レイヤー3) | マゼンタ |
| L4 | 黄 |
