> ※2019/09/10時点での導入手順。PlayServicesResolverは最新のやつを  
　別でダウンロードしてきてAssetsファイル直下に入れてください。 
  
1. GooglePlayGamesのプラグイン（バージョンは0.9.64）をプロジェクトにインポート  
   インポートするときは、PlayServicesResolverのチェックを外す。
  
2. C:\Users\ユーザー名\AppData\Local\Android\Sdk\extras\google に入ってる  
   「google-play-services」をAssets\Plugin/\ndroidの中へコピー。  
   macはファイルの場所わかんないので頑張って調べてちょ。 
  
3. UnityメニューバーのWindow > Google Play Games > Setup > Android setup...をクリック。  
   GooglePlayConsoleで取得したリソースを入力し、set upをクリック。  
  
4. Assets\GooglePlayGames\Plugin\Android\GooglePlayGamesManifest.plugin\  
   AndroidManifest.xmlに次の内容を追記。  
   似たようなのが上らへんにあるのでそれのすぐ下に入力すればおｋ。   
   `<uses-permission android:name="android.permission.INTERNET"/>`    
  
5. UnityメニューバーのAsset > Play Services Resolver > Android Resolver > Force Resolveを実行  