# MoreShortswords

`MoreShortswords`はショートソードを追加するtModLoaderのModです。

このプロジェクトは`Shortswords+`（ https://github.com/msb165/ShortswordsPlus ）v0.8をForkして作成しています。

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

性能はv1.4.4以降のVolcanoの性能に寄せる。

## Saw Blade

Iron Bar or Lead Barでクラフトできるようにする。

モーションはそのまま、マウスカーソルの方向に突き出せるようにする。

ノックバックはゼロ・Modifierによる大きさの変更も受けない。

入手次期が序盤になるため、ダメージを抑える。

単純なDPSではIron ShortswordやLead Shortswordを上回るような調整にする。

## Daylight's Abomination

性能はそのまま。

必要な素材をFrozen Shortsword + Shortsword of Glass + Molten Shortsword + Moonlightにする。

素材のMoonlightの入手次期が後ろにずれることもあって製作コストは微増。

追加するResonance Rapier・Bloody Bonerが実装できたら、Frozen Shortswordの代わりにこれらを素材にする。

# 追加するショートソードの方針メモ

## Butterfly Knife

Flymealのショートソード版。

Gold Shortsword or Platinum Shortsword + 任意のButterflyでクラフト。

Butterfly Knifeという名前だが、柄と鍔にあたる部分には蝶があしらわれているキュートなショートソード。

*Floats like a butterfly, stabs like a knife. Can hurt friendly NPCs.*

## Kodachi

旅商人 or 新月のスケルトン商人から購入。

性能は旧Arkhalisと同等。

## Resonance Rapier

Demonite Barでクラフト。刺突をヒットさせると、追加で斬撃をヒット。

その名の通り、レイピアの形状をしている。

*Successful thrusts resonate with a secondary slash.*

## Bloody Boner

Crimtane Barでクラフト。デバフ「Blood Butchered」を付与。

血塗られた骨すき包丁。骨すき包丁は英語で「Boning knife」。

「Boner」はスラングで**アレ**な意味があるので子供は検索しないように。

*It's a boning knife. What did you think it was?*

## Wanderer's Sword

Spider Fang ＋ Soul of Nightでクラフト。

某メトロイドヴァニアの主人公の武器をモチーフにした武器。

右クリックで下切り。

下切りをヒットさせるとジャンプ。

*No mind to think. Only a nail to swing.*

## Prime Saw

スケルトロンプライムのチェーンソーの腕から100%ドロップ。

Saw Bladeに純粋なダメージ強化を施したネタ武器。

## Deadeye

Dark Shard + Soul of Sightでクラフト。

クリティカル率4%。

攻撃をヒットさせた敵に専用デバフ「Deadeye’s Mark」（仮称）を付与。

Deadeye's Markには蓄積値があり、1~9まで、攻撃をヒットさせるたびに段階的に上昇する。

Deayeye's Markの蓄積値が増えるごとにDeadeyeによる攻撃のクリティカル率が基礎クリティカル%ずつ上昇する。

Modifierがない状態で最大40%・クリティカル率が最大になるModifierで最大90%まで上昇する。

デバフ状態の敵はHunter Potionを飲んだ時のように緑色にマークされ、敵の頭上には目が表示される。

Deadeye's Markの蓄積値が1~8の時は半分開いた目、蓄積値が最大の9の時は見開かれた目が表示される。

このデバフは最大で3秒なので、連続で攻撃をヒットさせても効果時間が3秒を超えることはない。

*The longer you stare, the clearer the weakness becomes.*

## Tidal Wiper

Duke Fishronから確率でドロップ。

某TPSゲームの短射程武器をモチーフにした武器。

左クリックで横切り、左クリック長押し→離して縦切り。

プレイヤーはインク残量を持つ。

縦切りはインクの消費量は多いがDPSは高い。横切りはインクの消費量は少ないがDPSは低い。

Sキーを押したときに下がブロックであれば潜伏する。

マウントに騎乗している状態では潜伏できない。

潜伏することでインクを高速に回復できる。

潜伏中は移動不可。

潜伏中はVortex Armorのステルスに相当するAggro（敵からの狙われやすさ）になる。

*You're looking fresh!*

## Phantom's Clarity

Kodachi + Ectoplasmでクラフト。

某STGに登場するキャラの愛刀のひとつをモチーフにした武器。

少し強化されたArkhalis + 一定間隔で射出される短めの斬撃。

*Cuts through hesitation itself.*
