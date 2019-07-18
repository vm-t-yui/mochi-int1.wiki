1. 後でTempファイルの中をいじるので、まずビルドしてTempファイルを作成する。（ビルドしないとTempファイルが作成されないので）  
  
2. GooglePlayGamesの最新のプラグインをプロジェクトにインポート  
  
3. Asset -> GooglePlayGames -> Plugin -> Android -> GooglePlayGamesManifest.plugin -> AndroidManifest.xmlに下記を追記。  
   `<uses-permission android:name="android.permission.INTERNET"/>`    
  
5. Force Resolveを実行  
  
6. 実績やリーダーボードを作成しているなら…  
   Window > Google Play Games > Setup > Android setup...をクリック。  
   開いたウィンドウのResources DefinitionにGooglePlayConsoleから取得して  
   きたリソースを入力。set upをクリック。  