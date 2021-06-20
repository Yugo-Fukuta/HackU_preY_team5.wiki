Youtube DataAPIのキーを取得する方法です。

Google Cloud Platformを使います。

## Step1 　プロジェクトの作成

![](https://user-images.githubusercontent.com/34850155/122663464-a451de00-d1d5-11eb-991d-2511a9b1e0e6.png)

## Step2 Youtube DataAPIv3を有効にします

検索窓にYoutubeと入れると出てくるので、有効にするをクリックしてください。

![](https://user-images.githubusercontent.com/34850155/122663526-0ad6fc00-d1d6-11eb-88e9-43c436a7e1f2.png)

![](https://user-images.githubusercontent.com/34850155/122663525-09a5cf00-d1d6-11eb-9980-83bb38759e8c.png)

## Step3 認証

APIとサービス->認証のページに飛びます。

![](https://user-images.githubusercontent.com/34850155/122663529-0d395600-d1d6-11eb-9f33-60587ccd23e7.png)

認証情報を作成->APIキーを作成を押すと、APIキーが発行されます。

![](https://user-images.githubusercontent.com/34850155/122663528-0ca0bf80-d1d6-11eb-820a-2b8822d70aec.png)


![](https://user-images.githubusercontent.com/34850155/122663527-0c082900-d1d6-11eb-8f01-38bfb022bd76.png)

## Step4 Youtube Data APIのみに制限

APIキーの名前を適当に決め、制限のところで先ほど有効にしたYoutube Data APIを指定し保存します。

![](https://user-images.githubusercontent.com/34850155/122663521-07dc0b80-d1d6-11eb-9c82-3c64ee8fe965.png)