1. 後でTempファイルの中をいじるので、まずビルドしてTempファイルを作成する。（ビルドしないとTempファイルが作成されないので）  
  
2. GooglePlayGamesの最新のプラグインをプロジェクトにインポート  
  
3. Asset -> GooglePlayGames -> Plugin -> Android -> GooglePlayGamesManifest.plugin -> AndroidManifest.xmlに下記を追記。  
   `<uses-permission android:name="android.permission.INTERNET"/>`  
   `<meta-data android:name="com.google.android.gms.games.APP_ID" android:value="@string/app_id" />`  
   `<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />`  
  
4. Temp -> StagingArea -> res -> values -> strings.xmlに下記を追記。  
   `<string name="app_id">Application ID</string>`  
   Application IDの部分にGooglePlayConsoleのアプリIDを入力  
   (テスト用：ca-app-pub-3940256099942544~3347511713)  

5. Force Resolveを実行

6. 実績やリーダーボードを作成しているなら…  
   Window > Google Play Games > Setup > Android setup...をクリック。  
   開いたウィンドウのResources DefinitionにGooglePlayConsoleから取得して  
   きたリソースを入力。set upをクリック。  