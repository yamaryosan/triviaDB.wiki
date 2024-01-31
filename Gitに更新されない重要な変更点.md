|内容|詳細|
|----|----|
|.envファイルのSESSION_DRIVERをfileからdatabaseにした|セッションの保存場所をDBに変更|
|.envファイルのQUEUE_CONNECTIONをsyncからdatabaseにした|非同期処理を実装するため。またキューのためのテーブルも作成した|
|.envファイルのFILESYSTEM_DISKをlocalのままにしている|本番環境ではpublicに変える必要がある|
|MAX_SEARCH_KEYWORD_LENGTHを30に設定した|元はなかった|