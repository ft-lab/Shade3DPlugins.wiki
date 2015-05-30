ここでは、RIB (RenderMan) Exporter for Shade 3Dを使ってRIBでできる表現についてサンプルを交えて列挙します。
サンプル自身はShade 3D ver.15.0.1で作成しました。
なお、本ページではどちらかというとRIBファイルの書き方的な部分にクローズアップして記載予定です。

Shade 3DでのRIB (RenderMan) Exporterプラグインのソース自身は https://github.com/ft-lab/Shade3DPlugins/tree/master/projects/RIBExporter で展開してます。

# マテリアルとして表現できること (RIB (RenderMan) Exporter ver.1.0.0.2 - )

RIB (RenderMan) Exporterでは、以下以外は割り当てることができません。

* マッピングレイヤでの拡散反射/バンプ/法線マップ/トリム/ボリューム減衰距離のマッピング指定
* マッピングレイヤでの反復指定
* マッピングレイヤでのイメージ/スポット/雲の割り当て
* マッピングレイヤでの色反転指定
* マッピングレイヤでの1つめの拡散反射イメージでの「アルファ透明」によるピクセル透過
* マッピングレイヤを複数重ねることが可能（ただし、合成は「通常」のみ）
* UVは1層のみ使用可能

反復/雲のProcedual texture/複数マッピングレイヤの重ね合わせのサンプルです。
RenderManとしてのパラメータは指定せず、そのままRIB出力してます。
画像はRenderManでのレンダリング結果になります。

サンプルshd : [mappingTest.shd](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/samples/mappingTest.shd?raw=true)

![rib_mappingTest.jpg](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/samples/images/rib_mappingTest.jpg)

Procedual textureと複数マッピングレイヤの重ね合わせでの汚れ表現のサンプルです。

サンプルshd : [multiTexture.shd](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/samples/multiTexture.shd?raw=true)

![rib_multiTexture.jpg](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/samples/images/rib_multiTexture.jpg)

# RIBでのマテリアル表現

RIBに出力したときのマテリアル表現で何ができるのかというのを列挙します。
RISモードでのGIレンダリングを使用するものとします。
