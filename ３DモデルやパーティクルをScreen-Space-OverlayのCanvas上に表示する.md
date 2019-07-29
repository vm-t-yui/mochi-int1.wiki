1. Render Textureを作成  
  
2. 表示用の別のカメラを作成し、次の項目を設定する。  
`Clear FlagをSolid Colorに変更しアルファを0にする`  
`Target Textureにさっき作成したRender Textureを設定`  
  
3. OverlayなCanvas上にRawImageを配置し、Textureにさっき作成したRender Textureを設定  