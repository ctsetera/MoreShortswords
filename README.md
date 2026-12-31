# Shortswords++

`Shortswords++`はショートソードを追加するtModLoaderのModです。

このプロジェクトは`Shortswords+`（ https://github.com/msb165/ShortswordsPlus ）をForkして作成しています。

最新のtModLoaderへの対応・リバランス・より多くのショートソードの追加を行う予定です。

# リバランスの方針メモ

## Cactus Shortsword

Keep.

## Frozen Shortsword

制作コストが軽いので、要求する素材を変更してコストを重くする。

## Shortsword of Glass

Blade of Grassがv1.4.4で葉を飛ばすようになったので、こちらも葉を飛ばすようにする。

素材にツタを要求してもいいかも。

## Warrior's Shortsword

ドロップ確率を下げる。

それに伴って性能を調整。

## Moonlight

スケルトロンのドロップにする。

スケルトロンのドロップにする理由は、バニラのスケルトンのドロップは他のボスに比べて見劣りしていて、スケルトロンの討伐=ダンジョンに入るための儀式になりがちで寂しいから。

それに伴って性能を強化する。

## Molten Shortsword

刀身を大きくする。

性能はv1.4.4以降のVlcanoの性能に寄せる。

## Saw Blade

Iron Bar or Lead Barでクラフトできるようにする。

モーションはそのまま、マウスカーソルの方向に突き出せるようにする。

ノックバックはゼロ・Modifierによる大きさの変更も受けない。

入手次期が序盤になるため、ダメージを一桁台まで小さくする。その代わり、手数を増やす。

単純なDPSではIron ShortswordやLead Shortswordを上回るような調整にする。

## Daylight's Abomination

性能はそのまま。

必要な素材をFrozen Shortsword + Shortsword of Glass + Molten Shortsword + Moonlightにする。

素材のMoonlightの入手次期が後ろにずれることもあって製作コストは微増。

# 追加するショートソードの方針メモ

## Butterfly Knife

Flymealのショートソード版。

Gold Shortsword or Platinum Shortsword + 任意のButterflyでクラフト。

Butterfly Knifeという名前だが、柄と鍔にあたる部分には蝶があしらわれているキュートなショートソード。

*Floats like a butterfly, stabs like a knife. Can hurt friendly NPCs.*

## Kodachi

旅商人から購入。性能はTerragrimと同等。

## Resonance Rapier

Demonite Barでクラフト。刺突をヒットさせると、追加で斬撃をヒット。

その名の通り、レイピアの形状をしている。

*Successful thrusts resonate with a secondary slash.*

## Bloody Boner

Crimtane Barでクラフト。デバフ「Blood Butchered」を付与。

血塗られた骨すき包丁。骨すき包丁は英語で「Boning knife」。「Boner」はスラングで**アレ**な意味があるので子供は検索しないように。

*It's a boning knife. What did you think it was?*

## Diamond Cutter

Diamondを素材にHardmode Anvilでクラフト。性能はArkhalisと同等。見た目はカッターナイフ。

## Tidal Wiper

実装できるか不明。

Duke Fishronから確率でドロップ。

某TPSゲームの短射程武器をモチーフにした武器。

*Tap to slash, hold to unleash a charged slash.*  

| フレーバーテキスト | ニュアンス |
|---|---|
| You're looking fresh! | ○○してるね！ |
| Stay fresh! | 初代○○○への直接的なオマージュ |
| Now that's fresh! | こいつは○○してるぜ！ |
| A fresh take on swordsmanship. | 剣術の新しい形。freshを使った言葉遊び |
| Fresh from the depths. | 深海から届いたばかり。フィッシュロンとスプラのダブルミーニング |

```
テラリアの設定・野獣の爪等のオート攻撃アクセによるオート攻撃は無効。

左クリックを押した長さで横切りか縦切り（タメ切り）を判断。

# 横切り

剣を振るモーションはTerragrim系統のような感じ。Terragrimよりは剣のリーチを長めに。

横切りではそこそこの射程の斬撃を飛ばす。

根元の剣・斬撃のダメージ・ノックバックはそこそこ。

斬撃の高さは1ブロック分。

カベは貫通しない。

マウスカーソルの方向に切りつける。斬撃を飛ばす方向もマウスカーソルの方向に。

# 縦切り（タメ切り）

左クリックを一定の時間押してから離すと縦切り（タメ切り）。

根元の剣・斬撃のダメージ・ノックバックは横切りよりも大きく。

斬撃の高さは水平に振った時で3ブロック分。

カベは貫通しないが、例えば、高さ2ブロック分のカベに阻まれた場合、残りの斬撃1ブロックは通過する。

剣を振るモーションは下から上に切り上げるような専用のモーション。

マウスカーソルの方向に切りつける。斬撃を飛ばす方向もマウスカーソルの方向に。

ただし、こちらは「縦切り」なので、剣の当たり判定はマウスカーソルの方向に左右45°の計90°設ける。

---

踏み込みも実装したい気持ちもあるけど、踏み込んだ先で敵に激突してダメージを食らう世界なのでナシでｗ
```

## Phantom's Clarity

Kodachi + Ectoplasmでクラフト。

某STGに登場するキャラの愛刀のひとつをモチーフにした武器。

少し強化されたArkhalis + 一定間隔で射出されるノックバック高めの斬撃。

*Cuts through hesitation itself.*
