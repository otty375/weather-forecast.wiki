# 事前準備編
## IntelliJでプロジェクトを開くとmainメソッドなどが赤字でエラーになる
### 考えられる原因
JDKが設定されていない
### 対処
以下の手順を参考にIntelliJのプロジェクト設定からJDKへパスが通るように設定してください

1. `File -> Project Structure...`をクリックしてください

<img width="240" alt="2019-02-24 18 40 52" src="https://user-images.githubusercontent.com/29173876/53297585-c2a4aa80-3863-11e9-9bf2-2dd629ec4a3b.png">

2. 左側のリストから`Project`を開いて右側画面の`Project SDK`の`New...`をクリックしてJDKが配置されている場所を指定してください

<img width="1016" alt="2019-02-24 18 38 54" src="https://user-images.githubusercontent.com/29173876/53297566-8e30ee80-3863-11e9-8ac4-3fe0d31f5451.png">

3. 以下のようにJDK設定ができたら`Apply`をクリックした後に`OK`をクリックしてください

<img width="1016" alt="2019-02-24 18 38 37" src="https://user-images.githubusercontent.com/29173876/53297565-8e30ee80-3863-11e9-9b4d-16b4a2c352fe.png">

## IntelliJから解答用プロジェクトを起動しようとしても`Run WeatherForecastApplication`が無い or WeatherForecastApplicationクラスの左に緑色の三角マークが出ない
### 考えられる原因
Mavenプロジェクトとしてフォルダを再帰的にインポートできていない
### 対処
[事前準備ページ](https://github.com/otty375/weather-forecast/wiki/Spring-&-Spring-Boot-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3-%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99%E3%83%9A%E3%83%BC%E3%82%B8)の「演習用プロジェクトのインポート」を参考に再度インポートを行ってください。

手順4の「Search for projects recursivelyにチェックを入れる」を確実に行ってください。

## 解答用プロジェクトの起動に失敗する
### 考えられる原因
JDKが設定されていない
### 対処
上記「IntelliJでプロジェクトを開くとmainメソッドなどが赤字でエラーになる」を参考に設定してください

# 演習編
## ソースコードをコピー＆ペーストしたら全体的に赤くエラー表示される
### 考えられる原因
演習ページからコピーするときの一部コピー漏れ（閉じカッコなど）
### 対処
もう一度全体を選択してコピー＆ペーストしてください

## 演習3-2 @GetMappingアノテーションが赤字でエラーになる
### 考えられる原因
pom.xmlの自動インポートがOFFになっていて追加したstarter-webのインストールができていない
### 対処
「演習1-1 Mavenの設定にspring-boot-starter-webを追加しよう」の「参考」の手順2.を参照してください

## 演習3-3 @RequestParamをペーストしたら全体的に赤くエラー表示される
### 考えられる原因
ペーストする位置が間違っている
### 対処
コメントが書かれている位置を参考にしてメソッドの第二引数の`String city`の前にペーストしてください

## 演習5-3, 6-1 フィールドをペーストしたら赤字でエラーになる
フィールドをペーストした時点ではエラーが出ます。その後のコンストラクタのペーストを行うとエラーが解消されます

## 演習9-2 アプリケーション起動時にエラーが出て失敗する
`Unable to start ServletWebServerApplicationContext due to missing ServletWebServerFactory bean.`というエラーが出る
### 考えられる原因
`@SpringBootApplication`アノテーションが付いていない
### 対処
演習9-1を行ってください

## 演習9-2 アプリケーション起動時にエラーが出て失敗する
`The Tomcat connector configured to listen on port 8080 failed to start. The port may already be in use or the connector may be misconfigured.`というエラーが出る
### 考えられる原因
既に同じポートでアプリケーションを起動中、もしくは何らかの原因でプロセスが正しく終了しなかった
### 対処
起動中のアプリケーションを終了させた上で再度起動してください

どこで起動しているか分からなくなってしまった場合は以下の方法でプロセスを終了することができます

（注意）同じポートを使用しているプロセスがweather-forecastのものだったら強制終了して構いませんが、全く別のアプリケーション等が使用している場合は強制終了していいものかどうか判断してください

Mac:
```
# ポート8080を使用しているプロセスIDを調べるコマンド
lsof -i -P | grep 8080

# プロセスを強制終了するコマンド
kill -9 {調べたプロセスID}
```

Windows:
```
# ポート8080を使用しているプロセスIDを調べるコマンド
netstat -ano | find ":8080"

# プロセスを強制終了するコマンド
taskkill /F /PID {調べたプロセスID}
```