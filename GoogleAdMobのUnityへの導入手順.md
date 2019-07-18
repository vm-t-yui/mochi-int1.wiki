1. GoogleMobileAds.unitypackageをプロジェクトにインポート  
  
2. goole_play_servicesをダウンロードしてきて、Asset -> Plugins -> Android の中に入れる。  
  
3. Asset -> Plugins -> Android -> GoogleMobileAdsPluginsに入っているAndroidManifest.xmlの以下の部分のvalueを変更  
`android:name="com.google.android.gms.ads.APPLICATION_ID"`  
`android:value="[ADMOB APPLICATION ID]"/>`  
(サンプルID：ca-app-pub-3940256099942544~3347511713)  

4. Force Resolveを実行  