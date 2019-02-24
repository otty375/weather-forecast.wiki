# はじめに  
事前準備に必要な手順は下記の通りです。

- Java8以上をインストールしておいてください。
  - https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
- IntelliJ IDEA Community Edition をダウンロード・展開しておいてください。
  - https://www.jetbrains.com/idea/download/
  - 文字コードはUTF-8に設定しておいてください。
- 演習用プロジェクトをクローンもしくはダウンロードしておいてください。
  - https://github.com/otty375/weather-forecast

## （2019/02/21追記）IntelliJにプラグインのインストール

今回のハンズオンではlombokというライブラリを使用するため、IntelliJにlombok用のプラグインをインストールします。

プラグインをインストールしなくてもアプリケーションの実行には影響しませんが、エディタ上で`Cannot resolve method 'getXxx()'`といったエラーが出てしまうため、以下の手順でインストールしてください。

***
1. `IntelliJ IDEA -> Preferences...`をクリックしてください。
<img width="188" alt="2019-02-21 19 44 38" src="https://user-images.githubusercontent.com/29173876/53163331-2be0af80-3611-11e9-8cc7-d672326345e1.png">

***
2. 左側のリストから`Plugins`を開き、右側の入力欄に`lombok`と入力して検索してください。

検索結果にある`Lombok Plugin`の`Install`をクリックし、インストールが終わると再起動を促されますので再起動してください。

※画面の見た目はIntelliJのバージョンによって異なる場合があります。

<img width="700" alt="2019-02-21 21 10 40" src="https://user-images.githubusercontent.com/29173876/53168348-c941e080-361d-11e9-8763-2e8285ab2d1d.png">

以上でIntelliJにプラグインのインストールは終了です。

## 演習用プロジェクトのインポート

IntelliJ IDEAで以下の手順でMavenプロジェクトとしてインポートしてください。

***
1. `File -> New -> Project from Existing Sources...`をクリックします

<img width="662" alt="2019-02-16 16 07 17" src="https://user-images.githubusercontent.com/29173876/53002348-e0db6680-346f-11e9-9e5c-58f170c8a5a5.png">

***
2. フォルダ選択画面になるので、演習用プロジェクトのフォルダ`weather-forecast`を選択してください


***
3. `Import project from external model`を選び`Maven`を選択して`Next`をクリックします

<img width="736" alt="2019-02-19 22 56 05" src="https://user-images.githubusercontent.com/29173876/53022200-054e3780-349e-11e9-9588-695263b2cae7.png">

***
4.`Search for projects recursively`にチェックを入れて`Next`をクリックします


<img width="736" alt="2019-02-19 22 56 15" src="https://user-images.githubusercontent.com/29173876/53022015-b3a5ad00-349d-11e9-8982-7370cb1c4c33.png">


***
5. `[weather-forecast-answer]`と`[weather-forecast-handson]`にチェックが入っていることを確認して`Next`をクリックします
<img width="736" alt="2019-02-24 16 39 02" src="https://user-images.githubusercontent.com/29173876/53296462-d5fb4a00-3852-11e9-9832-92eb2a01d97c.png">

***
6. その後はデフォルトの設定で`Finish`まで進んでください。


以上でプロジェクトのインポートは終了です。

## 解答用プロジェクトの起動

ハンズオンで使用する解答用プロジェクトが起動するかどうか確認します。

IntelliJから起動する場合： 

以下のファイルを開いてください。

`weather-forecast-answer/src/main/java/com/example/weatherforecast/WeatherForecastApplication.java`

IntelliJメニューの`Run -> Run WeatherForecastApplication`を選択するか、` WeatherForecastApplication`クラスの左にある緑色の三角マークをクリックしてください。

ターミナル等から起動する場合： 

`weather-forecast-answer`フォルダに移動して以下のコマンドを実行してください。
```
./mvnw spring-boot:run
```

アプリケーションの起動に成功したら、ブラウザから以下のURLにアクセスしてください。

```
http://localhost:8080/weather
```
以下のような画面が表示されればOKです！

<img width="413" alt="2019-02-16 15 55 37" src="https://user-images.githubusercontent.com/29173876/52895864-8fc73a80-3203-11e9-849f-2a00aca55661.png">

動作確認が終わったらアプリケーションを終了させましょう。

IntelliJで終了する場合は、起動ログの左のメニューの赤い四角をクリックします。

ターミナル等から終了する場合は`control + c`です。


***
以上で事前準備は終了です。