# ARKitプラグインの変更について
ARKitプラグインはAsset Storeからは提供されなくなりました。
Unityが公開している[こちらのページ](https://bitbucket.org/Unity-Technologies/unity-arkit-plugin/downloads/)から「リポジトリをダウンロードする」をクリックしてダウンロードしてください。
（ARKitプラグインはdeprecatedとなったためARKitの新機能を使用するにはAR Foundationを使うようにとの記述がありますが、このプロジェクトの使用範囲ではARKitプラグインもまだ有効です。）

## プロジェクトを作成してARKitプラグインを組み込む方法
* Unityで新規プロジェクトを作成する
  * （Unityのバージョンは**2019.2系であればビルドできます**。2019.3以降はARKitプラグインを組み込んだ状態ではエラーが出てビルドできません。）
* 上記ページからダウンロードされるファイルはzip形式で圧縮されているためダブルクリックして展開する
* 展開したフォルダのAssetsの下にあるUnityARKitPluginフォルダをドラッグして、UnityのエディターのプロジェクトウィンドウのAssetsの下にドロップする

## ソースコードの修正
上記方法でARKitプラグインを組み込んだ場合ソースコードを下記のように修正してください。（GitHubにあるリポジトリのソースコードは修正済みです）
* [CatControl.csの修正（差分表示）](https://github.com/ktaka/ARKitten/commit/c306f4ae2acce736cedaf6b9d3fea44460ca5dcf)


