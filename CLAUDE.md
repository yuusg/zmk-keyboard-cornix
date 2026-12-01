# Cornix（ZMK）キーマップ

JZF Cornix（左右分割キーボード）の ZMK 設定。普段編集するのは `config/cornix.keymap`。

- キー番号の対応表: `config/includes/cornix54.h`（外側の列 0・12・24／11・23・37、親指 41〜46、最下段 38〜40・47〜49）
- レイヤー（上から）: Win, Mac, Nav（Space 長押し・Win）, Fn（Space 長押し・Mac）, Sym（`-` 長押し）, Sys, Mouse, ScWin, ScMac
- 変更は main に直接コミットしてよい

## キー配置図の更新

キーマップを変えたら、図も作り直して一緒にコミットする（`cornix.yaml`・`cornix.svg`）。

```sh
keymap parse -z config/cornix.keymap > cornix.yaml
keymap draw -j boards/jzf/cornix/metadata/cornix_qmk.json -l LAYOUT_50 cornix.yaml > cornix.svg
```

`-j` でリポジトリ内のレイアウト定義を使うので、ネットにつながらなくても描ける。

## ビルドと書き込み

- ローカルには west がないので、ビルドは GitHub Actions でしか確かめられない。
- `build.yml` には push トリガーもあるが、実際には自動で動いたことがない。push したら Actions →「Build ZMK firmware」→「Run workflow」（main）で手動実行する。
- Artifact は「firmware」1つにまとまる。書き込むのは次の2つ。
  - 左: `cornix_left_default_nosd.uf2`
  - 右: `cornix_right_nosd.uf2`
