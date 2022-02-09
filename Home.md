# adjustgpx-gui (AdjustTerra)

## 概要

### GPSログとJPEGの更新日付を付きあわせてJPEGのEXiFに位置情報を書き込む

![adjustGPX1.png](https://qiita-image-store.s3.amazonaws.com/0/25141/8b12f3f9-d89f-af2e-ee06-99a465af6bf8.png)

GPXファイルとファイル更新日時を付きあわせてJPEGのEXIFに書き込むツールです。

これを使って JPEGファイルのEXiF情報に位置情報を設定することができます。

![adjustGPX2.png](https://qiita-image-store.s3.amazonaws.com/0/25141/a2b9e8c3-159c-c679-f7ee-03f95ccf46a0.png)


## Downloads

- [repository - haya4 - osm.surveyor.adjustgpx-gui](http://surveyor.mydns.jp/archiva/#artifact~haya4/osm.surveyor/adjustgpx-gui)

## How to

ここでは 私の自作ツールを使ってEXiFに位置情報を書き込む方法を説明します。

1. **Java実行環境**をインストールしてください。インストール方法は割愛します。

2. [adjustgpx-gui-5.4.3-jar-with-dependencies.jar](http://surveyor.mydns.jp/archiva/#artifact-details-download-content~haya4/osm.surveyor/adjustgpx-gui/5.4.3)をダウンロードする

3. ダウンロードした ZIPファイルをホームディレクトリ(`~/adjustgpx`)に展開する

4. Jarファイルをダブルクリックする

5. *adjustgpx* の画面が開いたら、「選択」ボタンを押して連番JPEGファイルが格納されているフォルダを**対象フォルダ**フィールドにセットする → 「次へ」
![Screenshot01.png](https://qiita-image-store.s3.amazonaws.com/0/25141/a9b26766-75d9-1634-5959-5dbf76ee3001.png)


6. 「選択」ボタンを押して任意のファイルを選択する → 「基準時刻画像」にファイルが選択される
  ![Screenshot03.png](https://qiita-image-store.s3.amazonaws.com/0/25141/0eb6a8f9-8bf6-b6fa-d1f5-a44c888964f5.png)
   → 「次へ」

7. そのまま「次へ」
![Screenshot04.png](https://qiita-image-store.s3.amazonaws.com/0/25141/8dfa79e9-e010-d8fd-5d55-93650ca60168.png)

8. 既に撮影時刻が設定されているので、そのまま「次へ」
![Screenshot05.png](https://qiita-image-store.s3.amazonaws.com/0/25141/8b17457f-0b41-4a00-0df7-fe75bde95a72.png)

9. *GPXフォルダ* に「`~/Movie2jpg-master/mapi/gpx`」をセットして、「次へ」
![Screenshot06.png](https://qiita-image-store.s3.amazonaws.com/0/25141/d5049847-0c13-fb80-1a02-150b770f8356.png)
  フォルダを設定した時は、そのフォルダ内のすべてのGPXファイルをひも付けの対象とします。
  GPXファイルを指定した時は、指定されたGPXファイルのみひも付けの対象とします。

10. *書き出しフォルダ* に「`~/Movie2jpg-master/mapi/gpx`」をセット
  ![Screenshot07.png](https://qiita-image-store.s3.amazonaws.com/0/25141/8dc8e4a8-0f32-44e2-6a1b-3e01176da0c2.png)
  - [x] 「EXIFの変換をする」にチェックをつける

11. 「処理実行」ボタン
  ![Screenshot08.png](https://qiita-image-store.s3.amazonaws.com/0/25141/4e954d83-fbf4-8c81-953b-d99538798688.png)
  「実行」ホタン

12. 処理が終わったら「閉じる」ボタン

```
  ~/Movie2jpg-master
  ┃
  ┗━ ~/Movie2jpg-master/mapi
  　　　┃
  　　　┗━ ~/Movie2jpg-master/mapi/gpx
  　　　　　　┃
  　　　　　　┗━ ~/Movie2jpg-master/mapi/gpx/XXX
  　　　　　　　　　┣━ 00001.jpg
  　　　　　　　　　┣━ 00002.jpg
  　　　　　　　　　┣━     :
  　　　　　　　　　┗━ 01861.jpg
```
  EXiFが付与されたファイルが `~/Movie2jpg-master/mapi/gpx` に作成されます。


## Development

- [Object](uml/AdjustTerra.object.png) [SRC](uml/AdjustTerra.object.pu)

- [Event.seq](uml/Event.seq.png) [SRC](uml/Event.seq.pu)

- [Main.class](uml/Main.class.png) [SRC](uml/Main.class.pu)

- [ParameterPanelFolder.seq](uml/ParameterPanelFolder.seq.png) [SRC](uml/ParameterPanelFolder.seq.pu)
