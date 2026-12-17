# XamPivotGrid 日付フォーマットを変更

XamPivotGrid で、日付の表示形式を変えるサンプルです。
フラットデータ用のキューブのメタデータ (`CubeMetadata`) に `DimensionMetadata` を追加し、`DisplayFormat` で書式を指定します。
このサンプルでは、日付を `yyyy/MM/dd hh:mm:ss` の形式で表示しています。

詳しい解説は、KB 記事「[XamPivotGrid 日付フォーマットを変更](https://kb.jp.infragistics.com/?p=1309)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](XamPivotGrid/MainWindow.xaml.cs): `DateTime` 型の階層 (年、半期、四半期、月、日付) を `HierarchyDescriptor` で定義し、`DimensionMetadata` の `DisplayFormat` に日付の書式を設定しています。
- [MainWindow.xaml](XamPivotGrid/MainWindow.xaml): `XamPivotGrid` と、`XamPivotDataSelector` を配置しています。
- [SampleData.cs](XamPivotGrid/SampleData.cs): ピボットグリッドに表示するサンプルデータです。

## 実行方法

Visual Studio でソリューション `XamPivotGrid.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.1 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.v19.1`, `InfragisticsWPF4.Olap.Xmla.v19.1`, `InfragisticsWPF4.Olap.v19.1`, `InfragisticsWPF4.Olap.FlatData.v19.1`, `InfragisticsWPF4.Editors.v19.1`, `InfragisticsWPF4.DragDrop.v19.1`, `InfragisticsWPF4.DataPresenter.v19.1`, `InfragisticsWPF4.Controls.Menus.XamDataTree.v19.1`, `InfragisticsWPF4.Controls.Grids.XamPivotGrid.v19.1`, `InfragisticsWPF4.Controls.Grids.XamPivotDataSlicer.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
