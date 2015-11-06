LoadDocumentメソッドは，fileNameを引数にとります．ということで，以下の順序で処理しています．

1. fileNameから，XmlReaderを作成．
2. root要素とversion属性の確認．
3. 読み込み処理の実行．
    1. Songs.RootDirectoryの設定(Path.GetDirectoryName(fileName)を設定する．ここでfileNameを使うことに注意)．
    2. songs要素の読み込み．
    3. questions要素の読み込み．

単一の形式だけを対象にするのであればこれでいいのですが，複数の形式に対応するにはどうすればいいでしょう？