## Abstract
- [ML で混雑予想をする #3](https://github.com/showwin/DisneyWT/issues/3) に関連
- 日時情報を用いてある日の混雑度を予測する
- 考えつくうちで最も単純な予測手法
- 精度は別にそんな高くない、土日に混むことが予測できてる（そりゃそう）ということはわかる

## Contents
### 特徴/目的変数
- [[機械学習による混雑度予想実装のアイデア]] の Lv.1 を利用
- 特徴: 日時情報
    - 年月日と曜日を分離して OneHot にエンコーディング
    - ex.) 2016-11-25 -> year=2016, month=11, day=25, weekday=金 -> OneHot に
    - だいたい50次元ぐらい
- 目的変数: その日の混雑度
    - 各営業日について、各アトラクション各ピリオドの待ち時間を全て合計
    - 空いてる日で10,000ぐらい、混んでる日で25,000とかそんぐらいになるっぽい

### 実験結果
![201608-201609による201610の予測](https://github.com/showwin/DisneyWT/wiki/images/20161127_heatmap_train201608-201609.png)

![201111-201609による201610の予測](https://github.com/showwin/DisneyWT/wiki/images/20161127_heatmap_train201111-201609.png)