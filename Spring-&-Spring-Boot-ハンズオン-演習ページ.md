# Spring & Spring Boot ハンズオン 演習ページ

## 演習0 SPRING INITIALIZRで最小限のプロジェクトを始めよう

### 演習0-1 プロジェクトのダウンロードとインポートをしよう
以下のURLからSpringBootプロジェクトをダウンロードできます。

https://start.spring.io/

デフォルトの設定のまま`Generate Project`を押してダウンロードしましょう。`demo.zip`というファイルがダウンロードされます。

`demo.zip`を任意の場所で解凍して下さい。`demo`フォルダが生成されます。

IntelliJ IDEAで`demo`フォルダをMavenプロジェクトとしてインポートして下さい。

IntelliJ IDEAでのインポート方法：

`File -> New -> Project from Existing Sources...` でdemoフォルダを選択して `Open`

# TODOキャプチャ

### 演習0-2 プロジェクトの内容物を確認しよう
- mvnw
  - Maven Wrapper
  - そもそもMavenとは
    - Javaのプロジェクト管理ツール。テストやコンパイルやjarの生成など行ってくれる
  - 端末にMavenがインストールされていなくてもMavenコマンドが実行できる
  - (Tips) Maven以外にgradleというツールを使用することもある
- pom.xml
  - Mavenの設定ファイル
  - parent： このプロジェクトの親プロジェクトを設定するところ
    - spring-boot-starter-parent
      - Spring Bootが用意してくれているstarter
  - dependencies：依存パッケージを設定するところ
    - spring-boot-starter
      - Spring Bootを使うためのstarter
    - spring-boot-starter-test
      - Spring Boot Testを使うためのstarter（今回はテストはハンズオン対象外です）
  - build：ビルドの設定をするところ
    - spring-boot-maven-plugin
      - 実行可能クラスの目印になるpublic static void main()メソッドを探す
      - クラスパスにある全てのjarたちを一つのjarにまとめてビルドする
- src/main/java/com/example/demo/DemoApplication.java
  - アプリケーションのエントリーポイント
  - @SpringBootApplicationアノテーションの中身を見てみよう
    - `右クリック - Go To - Declaration`
    - Macはcommandを押しながらクリックでも飛べます
    - @EnableAutoConfiguration
    - @SpringBootConfiguration
    - @ComponentScan

## 演習1 weather-forecastアプリケーションの実装を始めよう

ここからはweather-forecastアプリケーションの実装を始めます。

今回のアプリケーションのシーケンス図は以下の通りです。

<img width="1000" alt="default" src="https://user-images.githubusercontent.com/29173876/52957235-9062fb00-33d4-11e9-8be4-f62713df7fab.png">

この流れを頭に入れつつ、Springアプリケーションの実装を始めていきましょう！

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

引き続きコントローラクラスを見てください。
サービスクラスを呼び出した後に以下の処理があることを確認してください。

```
        model.addAttribute("title", weatherForecast.getTitle());
        model.addAttribute("forecasts", weatherForecast.getForecasts());
```

Modelとはこの後出てくるビューテンプレートにデータを受け渡すために使用されるものです。

addAttributeメソッドの第一引数が渡したいデータの名前, 第二引数が渡したいデータになります。

"title"に設定しているweatherForecast.getTitle()は文字列です。

"forecasts"に設定しているweatherForecast.getForecasts()はForecastオブジェクトのListです。

このように単純な文字列だけでなくオブジェクトを渡すことができます。

この後ビューを確認するときにも"title"と"forecasts"というデータ名が出てきます。


### 演習8-2 コントローラ層でビュー名を返していることを確認しよう（編集不要）

引き続きコントローラクラスを見てください。

modelへのデータのセット処理を呼び出した後に以下の処理があることを確認してください。

```
        return "weather";
```

ここでリターンしている文字列はビュー名です。

このままではこのビューの配置場所はわかりませんが、
ViewResolverによってビューの完全パスが解決されて場所を特定することができます。
今回の場合はデフォルトで
src/main/resources/templatesフォルダ配下にあるhtmlファイルのうち名前が一致するものが該当します。

### 演習8-3 ビュー名に対応したHTMLファイルを確認しよう（編集不要）

以下のファイルを見てください。
src/main/resources/templates/weather.html



### 演習8-4 Thymeleafの確認をしよう（編集不要）

以下のh1タグを見てください。
```
<h1 th:text="${title}"></h1>
```

`th:text="${title}"`は今回使用しているThymeleafの記法です。

`${title}`の部分は先ほどmodelで設定したデータの名前と対応しています。
```
        model.addAttribute("title", weatherForecast.getTitle());
```

実際に生成されるhtmlは以下のようになります。

```
<h1>東京都 東京 の天気</h1>
```

以下のtableタグ内の一部を見てください。
```
    <tr th:each="forecast : ${forecasts}" th:object="${forecast}">
        <td th:text="*{date}"></td>
        <td th:text="*{telop}"></td>
        <td><img th:src="*{image.url}"></td>
    </tr>
```

`th:each="forecast : ${forecasts}" th:object="${forecast}`は今回使用しているThymeleafの記法です。

`${forecasts}`の部分は先ほどmodelで設定したデータの名前と対応しています。
```
        model.addAttribute("forecasts", weatherForecast.getForecasts());
```

`th:each="forecast : ${forecasts}"`の部分でコントローラから渡ってきたForecastオブジェクトの配列のループ処理を行っています。

それに続く`th:object="${forecast}`の記載は、ループ処理で取り出したtdタグでdateやtelopなどを取り出すときの記述量を省略するための記載です。

```
        <td th:text="*{date}"></td>
        <td th:text="*{telop}"></td>
        <td><img th:src="*{image.url}"></td>
```

参考：Thymeleafについて詳しく知りたい場合は公式ページをご覧ください。
https://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf_ja.html

## 演習9 例外ハンドリングを設定
### 演習9-1 例外をスローしている処理を確認しよう（編集不要）

ここまでの演習で正常処理の実装が完了しました。

ここからは異常系として、cityパラメータに適当な文字列を入力された時に何かしらのエラーを返す処理を実装します。

以下のファイルをみてください。
src/main/java/com/example/weatherforecast/resource/CityEnum.java

このEnumでは都道府県の県庁所在地のID番号を紐付けています。

getCityメソッドをみてください。

引数で渡された地域が存在しない場合はCityNotFoundExceptionという例外をスローしていることを確認してください。


### 演習9-2 コントローラ層で例外をハンドリングしてみよう

CityEnumでスローされた例外をコントローラクラスでハンドリングする設定を追加します。

以下のファイルをみてください。
src/main/java/com/example/weatherforecast/controller/WeatherController.java

handleErrorメソッドはerrorというビュー名を返すだけのメソッドです。

errorページではビューに値を埋め込んでいないため、Modelに値をセットする処理はありません。

このメソッドでCityNotFoundExceptionをハンドリングするため、メソッドに以下のアノテーションを付けてください。
```
@ExceptionHandler({CityNotFoundException.class})
```

### 演習9-3 例外が起きたときのビューを確認しよう（編集不要）

CityNotFoundExceptionが起きた時のビューを確認しましょう。

以下のファイルをみてください。
src/main/resources/templates/error.html

このhtmlファイルでは値の埋め込みは行わないため、単純なhtmlファイルとなっています。


## 演習10 アプリケーションを実行してみよう
### 演習10-1 エントリーポイントにSpringBootの設定をしよう

以下のファイルを見てください。
src/main/java/com/example/weatherforecast/WeatherForecastApplication.java

ここにあるmainメソッドがエントリーポイントです。

クラスに@SpringBootApplicationを付けましょう。

### 演習10-2 アプリケーションを起動しよう

ここまで来たら全てのコンパイルエラーが解消されてアプリケーションが実行できる状態です。

アプリケーションを起動してみましょう。

IntelliJから起動する場合は
メニューのRun - Run WeatherForecastApplicationを選択するか、
WeatherForecastApplicationクラスの左にある緑色の三角マークをクリックしてください。

ターミナル等から起動する場合は、weather-forecast-answerフォルダに移動して以下のコマンドを実行してください。
```
./mvnw spring-boot:run
```

以下のようなINFOログが出ることを確認してください。
```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.2.RELEASE)

2019-02-18 21:54:05.343  INFO 896 --- [           main] c.e.w.WeatherForecastApplication         : Starting WeatherForecastApplication on 
// 省略
2019-02-18 21:54:08.286  INFO 896 --- [           main] c.e.w.WeatherForecastApplication         : Started WeatherForecastApplication in 3.861 seconds (JVM running for 20.926)

```


参考：
`./mvnw spring-boot:run`コマンドは以下の2つのコマンドと同等です。
```
./mvnw package
java -jar target/weather-forecast-0.0.1-SNAPSHOT.jar
```

`./mvnw package`はMavenコマンドの一つでプロジェクトのビルドを行いjarファイルを生成してくれます。

ビルド生成物はtargetフォルダに生成されます。

`java -jar target/weather-forecast-0.0.1-SNAPSHOT.jar`でjarファイルを起動しています。


### 演習10-2 アプリケーションを画面で確認しよう

アプリケーションの起動に成功したら、ブラウザから以下のURLにアクセスしてください。

```
http://localhost:8080/weather
```

以下のような画面が表示されればOKです！

# TODO チャプチャ

### 演習10-3 リクエストパラメータを設定した時の動作を確認しよう

リクエストパラメータで地域を選択できるように実装しました。

以下のようにcityパラメータに適当な都道府県名を指定してアクセスしてください。
```
http://localhost:8080/weather?city=kanagawa
```

指定した都道府県の画面が表示されればOKです！

### 演習10-3 エラーが起きた時の動作を確認しよう

リクエストパラメータで都道府県以外の文字列が指定された時はエラーページに遷移するように実装しました。

以下のようにcityパラメータに適当な文字列を指定してアクセスしてください。
```
http://localhost:8080/weather?city=hoge
```

`対応していない地域が指定されました。`という画面が表示されればOKです！


### 演習10-4 アプリケーションの起動ログを見てみよう

ここでブラウザではなくアプリケーションのログをみてみましょう。

アプリケーションのログをみてみると、組み込みTomcatやWebApplicationContextが初期化されていることがわかります。

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.2.RELEASE)

2019-02-18 21:59:10.044  INFO 931 --- [           main] c.e.w.WeatherForecastApplication         : Starting WeatherForecastApplication v0.0.1-SNAPSHOT on xxx.local with PID 931 (/Users/xxx/project/workspace/weather-forecast/weather-forecast-answer/target/weather-forecast-0.0.1-SNAPSHOT.jar started by xxx in /Users/xxx/project/workspace/weather-forecast/weather-forecast-answer)
2019-02-18 21:59:10.049  INFO 931 --- [           main] c.e.w.WeatherForecastApplication         : No active profile set, falling back to default profiles: default
2019-02-18 21:59:12.047  INFO 931 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2019-02-18 21:59:12.124  INFO 931 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2019-02-18 21:59:12.124  INFO 931 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.14]
2019-02-18 21:59:12.143  INFO 931 --- [           main] o.a.catalina.core.AprLifecycleListener   : The APR based Apache Tomcat Native library which allows optimal performance in production environments was not found on the java.library.path: [/Users/xxx/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.]
2019-02-18 21:59:12.345  INFO 931 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2019-02-18 21:59:12.346  INFO 931 --- [           main] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 2195 ms
2019-02-18 21:59:12.760  INFO 931 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2019-02-18 21:59:13.296  INFO 931 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2019-02-18 21:59:13.301  INFO 931 --- [           main] c.e.w.WeatherForecastApplication         : Started WeatherForecastApplication in 3.923 seconds (JVM running for 4.544)
```


またブラウザからアクセスした時にはSpring MVCのDispatcherServletが初期化される様子がわかります。

```
2019-02-18 22:03:28.619  INFO 931 --- [nio-8080-exec-3] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2019-02-18 22:03:28.619  INFO 931 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2019-02-18 22:03:28.629  INFO 931 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Completed initialization in 10 ms
```

### 演習10-3 アプリケーションを終了しよう

動作確認が終わったらアプリケーションを終了させておきましょう。

IntelliJで終了する場合は、起動ログの左のメニューの赤い四角をクリックします。

ターミナル等から終了する場合は`control + c`です。


以上で演習は終了です。