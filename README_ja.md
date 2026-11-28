# EZPlants
[English](./README.md)

Pythonで作成した植物データベースアプリケーションです。

植物の情報を管理したり、栽培条件をグラフで確認したりできます。

## 機能

- 植物データの追加・更新・削除
- 植物名による検索
- 適温範囲の表示
- 栽培スケジュールのガントチャート表示
- [Waterflow](https://github.com/nycodesea/ez-life-waterflow)からの水やり記録の表示
- SQLiteデータベースを使用

## スクリーンショット

![入力フォーム](assets/EZPlants1.png)
![グラフ](assets/EZPlants2.png)

## インストール

```bash
git clone https://github.com/nycodesea/EZPlants.git
cd EZPlants
uv sync
```

## 使い方

```
uv run python app.py
```

表示されたURLをブラウザで開いてください。

以下の操作ができます。

- 植物データの追加・更新・削除
- 植物の検索
- 温度グラフの表示
- ガントチャートによる栽培スケジュールの表示
- Waterflowによる水やり記録の確認

## 今後の予定

- 他のEZアプリケーションとの連携
- EZPlantsを植物情報の中心となるデータベースとして使用する
- ~~[EZ WaterFlow](https://github.com/nycodesea/ez-life-waterflow)と連携した自動水やり~~

## ライセンス

MIT License
