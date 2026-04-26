# Day061 Story — Gap Chore Slotter

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day061専用にテーマをseed固定して再生成時の見た目を安定化
- productivity用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: gap_chore_slotting
- Mechanic: fit_pack
- Input/Output: task_cards -> fit_combo_board
- Audience Promise: 今やる家事の組み合わせがすぐ決まる。
- Publish Hook: 家事ごとの所要時間と場所を自分で足すと、今の空き時間に入る組み合わせだけが残る。
- Complexity Tier: small
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day061｜すきま家事差し込み盤
短い空き時間に入る家事を決めやすくするためのツールです。
