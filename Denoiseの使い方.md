このDenoiseの出力は、RIB Exporter ver.1.1.0.5以降に使用できます。

Shade3DでRIBエクスポート時に、「レンダリング」タブの「Denoise」チェックボックスをオンにして出力します。  
![RIBエクスポートのDenoiseチェックボックス](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/wiki_images/RIBExporter_denoise_01.png)

Denoise処理は、レンダリング後のフィルタ処理で2段階のコマンドライン操作が必要です。  
コマンドラインで、
> prman xxx.rib

としてレンダリングを行います。レンダリングが終わると、
「xxx.tiff」（もしくはxxx.exr）と「xxx.variance.exr」というファイルが出力されます。  
「xxx.tiff」がまだDenoise処理前のレンダリング画像、「xxx.variance.exr」がDenoiseに渡す情報を詰め込んだファイルです。  
![Denoise前](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/wiki_images/RIBExporter_denoise_02.jpg)

コマンドラインで、
> denoise xxx.variance.exr

とすると、「xxx.filtered.exr」というファイルが出力されます。  
これがDenoise後のレンダリング結果のファイルになります。  
![Denoise後](https://github.com/ft-lab/Shade3DPlugins/blob/master/projects/RIBExporter/wiki_images/RIBExporter_denoise_03.jpg)

Denoiseを使用することで、少ないサンプリング数(上記画像はmaxsamples 32)で、高周波ノイズを抑えた画像を得ることができます。  

