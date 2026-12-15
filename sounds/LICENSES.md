# 同梱音源の出典とライセンス

同梱の音源を追加したら、ここに1行ずつ書き足す。

| ファイル | 内容 | 出典 | ライセンス | 加工 |
| --- | --- | --- | --- | --- |
| hee.wav | へぇ（仮） | 自作（scripts/gen-sounds.mjs で合成） | 自作のため制限なし | なし |
| seikai.wav | 正解（ピンポーン） | 自作（同上） | 自作のため制限なし | なし |
| fuseikai.wav | 不正解（ブブー） | 自作（同上） | 自作のため制限なし | なし |
| hakushu.wav | 拍手 | 自作（同上） | 自作のため制限なし | なし |
| fanfare.wav | ファンファーレ | 自作（同上） | 自作のため制限なし | なし |
| gong.wav | ゴング | 自作（同上） | 自作のため制限なし | なし |
| mokugyo.wav | 木魚 | 自作（同上） | 自作のため制限なし | なし |
| bonsho.wav | 梵鐘 | 自作（同上） | 自作のため制限なし | なし |
| ambient/takibi.m4a | 焚き火 | Glaneur de sons（Wikimedia Commons「Campfire sound ambience.ogg」） | CC BY 3.0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/ame.m4a | 雨 | cori（Wikimedia Commons「Rain against the window.ogg」） | パブリックドメイン | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/raiu.m4a | 雷雨 | Serg Childed（Wikimedia Commons「Summer thunderstorm in the woods.ogg」） | CC BY-SA 4.0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/nami.m4a | 波 | Groov3（Wikimedia Commons「NausetBeach.ogg」） | CC BY-SA 4.0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/suikinkutsu.m4a | 水琴窟 | Fg2（Wikimedia Commons「Suikinkutsu-LS100128.ogg」） | パブリックドメイン | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/shishiodoshi.m4a | 鹿威し | Fg2（Wikimedia Commons「Shishiodoshi-LS100103.ogg」） | パブリックドメイン | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/chime.m4a | ウィンドチャイム | stephan（Wikimedia Commons「Windchime.ogg」） | パブリックドメイン | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/mushi.m4a | 虫の声 | Serg Childed（Wikimedia Commons「Crickets choir.ogg」） | CC BY-SA 4.0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/kissaten.m4a | 喫茶店 | Marble Toast（Wikimedia Commons「Cafe ambiance.ogg」） | CC0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/ressha.m4a | 列車 | Jidanni（Wikimedia Commons「Taiwan railways EP727 train cars sounds.ogg」） | CC0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/sunaarashi.m4a | 砂嵐 | このアプリで合成（ホワイトノイズ） | — | scripts/gen-noise.mjs で作った。録音素材は使っていない |
| ambient/yawaraka.m4a | やわらかい砂嵐 | このアプリで合成（ピンクノイズの高い音を和らげ、ゆっくり強弱を付けた） | — | scripts/gen-noise.mjs で作った。録音素材は使っていない |
| ambient/keiryu.m4a | 渓流 | jackthemurray（Wikimedia Commons「433589 jackthemurray stream-river-water-up-close.wav」） | CC0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/shinrin.m4a | 森林 | Evillan（Wikimedia Commons「Waidachswald Oberschefflenz Abend 20250616 2005.ogg」） | CC0 | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/danro.m4a | 暖炉 | ezwa（Wikimedia Commons「Dry grass burning in open fireplace.ogg」） | パブリックドメイン | 一部を切り出し、つなぎ目の無いループにし、音量を調整（scripts/build-ambient.mjs） |
| ambient/uchusen.m4a | 宇宙船 | このアプリで合成（機関の低いうなりと、こもった空調の風） | — | scripts/gen-noise.mjs で作った。録音素材は使っていない |

効果音の8個（*.wav）は、本物の音源を用意するまでの仮の合成音。差し替えたら、その行の出典とライセンスを書き直す。

## 環境音（ambient/）の出典

Wikimedia Commons の録音を加工して使っている。CC BY-SA 4.0 の素材から作った ambient/raiu.m4a・ambient/nami.m4a・ambient/mushi.m4a は、同じ CC BY-SA 4.0 で提供する。

- 焚き火：https://commons.wikimedia.org/wiki/File:Campfire_sound_ambience.ogg （CC BY 3.0 https://creativecommons.org/licenses/by/3.0/ ）
- 雨：https://commons.wikimedia.org/wiki/File:Rain_against_the_window.ogg
- 雷雨：https://commons.wikimedia.org/wiki/File:Summer_thunderstorm_in_the_woods.ogg （CC BY-SA 4.0 https://creativecommons.org/licenses/by-sa/4.0/ ）
- 波：https://commons.wikimedia.org/wiki/File:NausetBeach.ogg （CC BY-SA 4.0）
- 水琴窟：https://commons.wikimedia.org/wiki/File:Suikinkutsu-LS100128.ogg
- 鹿威し：https://commons.wikimedia.org/wiki/File:Shishiodoshi-LS100103.ogg
- ウィンドチャイム：https://commons.wikimedia.org/wiki/File:Windchime.ogg
- 虫の声：https://commons.wikimedia.org/wiki/File:Crickets_choir.ogg （CC BY-SA 4.0）
- 喫茶店：https://commons.wikimedia.org/wiki/File:Cafe_ambiance.ogg （CC0 https://creativecommons.org/publicdomain/zero/1.0/ ）
- 列車：https://commons.wikimedia.org/wiki/File:Taiwan_railways_EP727_train_cars_sounds.ogg （CC0）
- 渓流：https://commons.wikimedia.org/wiki/File:433589_jackthemurray_stream-river-water-up-close.wav （CC0）
- 森林：https://commons.wikimedia.org/wiki/File:Waidachswald_Oberschefflenz_Abend_20250616_2005.ogg （CC0）
- 暖炉：https://commons.wikimedia.org/wiki/File:Dry_grass_burning_in_open_fireplace.ogg （パブリックドメイン）

素材そのものは大きいのでリポジトリに入れない。作り直すときは上のページから取ってきて、node scripts/build-ambient.mjs <素材のフォルダ> <ffmpeg> を流す。
