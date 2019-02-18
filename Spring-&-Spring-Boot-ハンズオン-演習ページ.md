# Spring & Spring Boot ハンズオン 演習ページ

# TODO シーケンス図を用意する

## 演習0 SPRING INITIALIZRで最小限のプロジェクトを始めよう
### 演習0-1 プロジェクトのダウンロードとインポートをしよう
以下のURLにアクセスしてください。

https://start.spring.io/

デフォルトの設定のまま`Generate Project`を押してください。demo.zipというファイルがダウンロードされます。

demo.zipを任意の場所で解凍して下さい。demoフォルダが生成されます。

IntelliJ IDEAでdemoフォルダをインポートして下さい。

IntelliJ IDEAでのインポート方法：

`File -> New -> Project from Existing Sources...` でdemoフォルダを選択して `Open`


# TODOキャプチャはる

### 演習0-2 プロジェクトの内容物を確認しよう
- mvnw
  - Maven Wrapper
  - そもそもMavenとは
    - Javaのプロジェクト管理ツール。テストやコンパイルやjarの生成など行ってくれる
  - 端末にMavenがインストールされていなくてもMavenコマンドが実行できる
  - (Tips)Maven以外にもgradleというツールがあります
- pom.xml
  - Mavenの設定ファイル
  - parent：
  - dependencies：依存パッケージを設定するところ
    - spring-boot-starter
      - Spring Bootを使うためのstarter
    - spring-boot-starter-test
      - Spring Boot Testを使うためのstarter（今回はテストは対象外です）
  - build：ビルドの設定をするところ
    - spring-boot-maven-plugin
      - 実行可能クラスの目印になるpublic static void main()メソッドを探す
      - クラスパスにある全てのjarたちを一つのjarにまとめてビルドする
- src/main/java/com/example/demo/DemoApplication.java
  - アプリケーションのエントリーポイント
  - @SpringBootApplicationアノテーションの中身を見てみよう
    - Mac: commandを押しながらクリック

# TODO windows

## 演習1 weather-forecastプロジェクトに必要な設定を追加しよう

### 演習1-1 Mavenの設定にspring-boot-starter-webを追加しよう
weather-forecast-handsonフォルダ配下のファイルを編集していきます。

IntelliJ IDEAでMavenプロジェクトとして開いて下さい。

weather-forecast-handson/pom.xmlを開いて下さい。

Webアプリケーションを作るために必要なStarterをspring-boot-starter-webを追加します。

`<dependencies> ~ </dependencies>`の間に以下の設定をコピペして下さい。

```
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

(Tips)pom.xmlの自動インポート設定をONにするとpom.xmlを修正するだけで自動でパッケージをインストールしてくれます。

# TODO設定方法かく

### 演習1-2 他のMavenの設定を確認しよう（編集不要）
`<dependencies> ~ </dependencies>`の間に`lombok`と`spring-boot-starter-thymeleaf`が設定済みであることを確認して下さい。

`lombok`はSpringとは関係のないライブラリで、getterメソッドやsetterメソッドなどを書く手間を省略するために設定してあります。

`spring-boot-starter-thymeleaf`はSpringBootのライブラリで、ViewテンプレートのThymeleafを使うために設定してあります。

## 演習3 使用するリソースを確認しよう
### 演習3-1 天気予報リソースクラスを確認しよう（編集不要）
以下のファイルを開いて下さい。

src/main/java/com/example/weatherforecast/resource/WeatherForecast.java

このクラスは外部の天気予報APIのレスポンスリソースです。
詳細な仕様を知りたい場合は以下のサイトを参照して下さい。
http://weather.livedoor.com/weather_hacks/webservice

### 演習3-2 lombokのアノテーションを確認しよう（編集不要）
クラスにlombokライブラリの@Getterアノテーションがついていることを確認して下さい。

このアノテーションをつけるとフィールドのgetterメソッドを自動で生成してくれます。
今回のようにフィールドが多い場合などにはかなりコード量を削減できます。

## 演習4 コントローラ層を作成しよう
### 演習4-1 コントローラの設定をしよう
以下のファイルを開いて下さい。

src/main/java/com/example/weatherforecast/controller/WeatherController.java

このクラスが今回のアプリケーションのコントローラクラスになります。

SpringにBean定義してほしいクラスだとわかるように`@Controller`アノテーションを付与して下さい。

### 演習4-2 リクエストマッピングの設定をしよう

getWeatherメソッドを確認して下さい。

`/weather`というURLに`GET`メソッドでリクエストが来た時にこのメソッドの処理に入るようにするため、
getWeatherメソッドに`@RequestMapping(value = "/weather", method = GET)`アノテーションをつけて下さい。

### 演習4-3 リクエストパラメータの設定をしよう

今回のアプリケーションではリクエストパラメータとして`city={都道府県をローマ字で指定}`を設定します。
getWeatherメソッドの第二引数の`String city`の前に`@RequestParam("city")`を設定して下さい。

この場合、cityパラメータがない時の設定がされていません。
`/weather`というエンドポイントでアクセスされた時にエラーになります。
# TODO　確認する

cityパラメータが省略された時は東京の天気を取得することにしたいので、`@RequestParam`の中身を以下のように設定して下さい。
`@RequestParam(name = "city", defaultValue = "tokyo")`

### 演習4-4 
```
ここに現時点のコントローラクラスの姿をかく
```

## 演習5 サービス層のJava Configファイルを作成しよう
### 演習5-1 Java Configファイルの設定をしよう
以下のファイルを開いて下さい。

src/main/java/com/example/weatherforecast/service/ServiceConfiguration.java

サービス層で使うクラスをJava ConfigベースでBean定義を行います。
このファイルはそのConfigファイルとして使用します。

SpringがConfigファイルだと気づけるように`@Configuration`アノテーションを付けて下さい。

### 演習5-2 RestTemplateをBean定義しよう

今回はSpringのRestTemplateクラスをBean定義します。

restTemplateメソッドを確認してください。

Bean登録したいRestTemplateというクラスをnewして返しています。

SpringにBean定義してほしいものだとわかるようにrestTemplateメソッドに`@Bean`アノテーションを付けてください。

補足：
RestTemplateとはREST APIを呼び出すためのHTTPクライアントクラスです。

今回は外部の天気予報APIを呼び出すために使用します。

今回は特に初期化処理は行わずにインスタンスの生成だけして返していますが、newしたインスタンスに対して初期値の設定などをしてからBean定義することも可能です。

例えばタイムアウト時間を独自に設定したいときなどです。


## 演習6 サービス層を作成してインジェクションしよう
### 演習6-1 サービスの設定をしよう
以下のファイルを開いてください。

このクラスが今回のアプリケーションのサービスクラスになります。

SpringにBean定義してほしいクラスだとわかるように`@Service`アノテーションを付与して下さい。

### 演習6-2 メソッドの処理を確認しよう（編集不要）

xxメソッドの処理を確認してください。

外部の天気予報APIを叩くためにrestTemplateのgetForObjectメソッドを呼び出しています。

getForObjectメソッドでは第一引数にURLを、第二引数にレスポンスのJavaオブジェクトを、第三引数にURLのテンプレート部分に代入する変数を指定しています。

### 演習6-3 RestTemplateをインジェクションしよう

サービスクラスではRestTemplateを使用したいので、サービスクラスにRestTemplateをインジェクションしましょう。

サービスクラスののフィールドに以下をコピペします。
```
private final RestTemplate restTemplate;
```

サービスクラスのコンストラクタを作成し、コンストラクタインジェクションの設定をしましょう。
今回はコンストラクタは一つなので@Autowiredアノテーションは省略可能ですが、インジェクションしていることをわかりやすくするために付与します。
```
```

### 演習6-4 最終形態
```

```


## 演習7 コントローラ層にサービス層をインジェクションしよう
### 演習7-1 WeatherServiceをインジェクションしよう

以下のファイルを開いてください。
コントローラクラスではWeatherServiceを使用したいので、コントローラクラスにWeatherServiceをインジェクションしましょう。

コントローラクラスののフィールドに以下をコピペします。
```
private final WeatherService weatherService;
```

コントローラクラスのコンストラクタを作成し、コンストラクタインジェクションの設定をしましょう。
今回はコンストラクタは一つなので@Autowiredアノテーションは省略可能ですが、インジェクションしていることをわかりやすくするために付与します。
```
```

補足：
コントローラクラスでフィールドとしてもつのはWeatherServiceImplクラスではなくWeatherServiceインターフェースとしています。

実装クラスではなくインターフェースにすることで、以下のようなメリットがあります。

- 実装クラスの変更がコントローラクラスに与える影響を最小限にすることができる
- 実装クラスが未完成でもコントローラクラスのテスト用にWeatherServiceインターフェースを実装したクラスを用意してコントローラクラスのテストを先に書くことができる

### 演習7-2 最終形態

## 演習8 コントローラ層からビュー層への受け渡しを確認しよう
### 演習8-1 コントローラ層でModelに情報を詰めていることを確認しよう（編集不要）
### 演習8-2 コントローラ層でビュー名を返していることを確認しよう（編集不要）
### 演習8-3 ビュー名に対応したHTMLファイルを確認しよう（編集不要）
### 演習8-4 Thymeleafの確認をしよう（編集不要）

## 演習9 アプリケーションを実行してみよう
### 演習9-1 エントリーポイントにSpringBootの設定をしよう
### 演習9-2 アプリケーションを実行しよう
- ./mvnw spring-boot:run
  - やっていることは、mvnw package & java -jar hogehoge.jar
### 演習9-2 アプリケーションを画面で確認しよう
### 演習9-3 アプリケーションの起動ログを見てみよう

## 演習10 例外ハンドリングを確認しよう
### 演習10-1 例外をスローしている処理を確認しよう（編集不要）
### 演習10-2 コントローラ層で例外をハンドリングしてみよう
### 演習10-3 例外が起きたときのビューを確認しよう
### 演習10-4 アプリケーションを起動して例外が起きた時の動作を確認しよう