# 学習結果追加ルール
## 学習結果を記載する場合
- 学習結果のスクリーンショットを画像ファイル(JPEG, PNG)で追加
- GoogleColabのファイルを変更し追加

### フォルダ構成ガイド
```
.
├── results
│   └── 2025 //2025年用
│        └── [your name] //追加する学習用フォルダ
│                 ├── result_[your name].jpg //学習結果のスクリーンショット
│                 ├── CycleGAN_[your name].ipynb //変更したファイル
│                 ├── MNIST_ML_[your name].ipynb //変更したファイル
│                 └── MNIST_Noise_[your name].ipynb //変更したファイル
├── CycleGAN.ipynb
├── LICENSE
├── MNIST_ML.ipynb
├── MNIST_Noise.ipynb
└── README.md
```

## コミットメッセージのルール
- `add:` 新機能追加
- `fix:` バグ修正
- `docs:` ドキュメント更新
- `refactor:` リファクタリング
- `chore:` 依存関係の更新

# ブランチ運用ルール

## ブランチの種類
| ブランチ名 | 役割 |
|------------|------------------------------|
| `main`     | 本番環境用 |
|`add/2025`  |2025年に行う春の講習会での学習結果をまとめる用|

## ブランチの作成方法
### 新たに学習結果を追加する場合
```bash
$ git checkout add/[year]
$ git pull origin add/[year]
$ git checkout -b result/[year]/[your name]
$ git push origin result/[year]/[your name]
```

## プルリクエストのルール
### プルリクエストの仕方
**New pull request**を押して，プルリクエストを作成する．
![プルリクエストの仕方](https://github.com/KIIIIT00/B3_Spring/blob/main/wiki_figs/pull_request.jpg)
プルリクエストをする際，compareの変更点をbaseに反映させる．
**Create pull request**を押して，コメントをし，プルリクエストをする．
![プルリクエストをするブランチの確認](https://github.com/KIIIIT00/B3_Spring/blob/main/wiki_figs/pull_base_compare.jpg)

### 追加内容
- 追加した内容を簡潔に説明
### プルリクエストをする際の注意点
- baseとcomareを間違わないようにする