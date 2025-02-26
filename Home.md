# 学習結果追加ルール
## 学習結果を記載する場合
- 学習結果のスクリーンショットを画像ファイル(JPEG, PNG)で追加
- GoogleColabのファイルを変更し

### フォルダ構成ガイド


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
$git checkout add/[year]
$git pull origin add/[year]
$git checkout -b result/[year]/[your name]
$git push origin result/[year]/[your name]
