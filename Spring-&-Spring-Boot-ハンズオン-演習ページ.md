# Spring & Spring Boot ハンズオン 演習ページ

## はじめに

講義パートの資料は以下にアップロードしてあります。

- [Spring & Spring Boot 基本のキ](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner)

また、本演習では事前準備が完了していることを前提にしています。事前準備が完了していない場合は下記のページから準備をお願いします。

- [Spring & Spring Boot ハンズオン 事前準備ページ](https://github.com/otty375/weather-forecast/wiki/Spring-&-Spring-Boot-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3-%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99%E3%83%9A%E3%83%BC%E3%82%B8)

エラーなどが発生した場合はトラブルシューティングページを参考にしてください。

- [Spring & Spring Boot ハンズオン トラブルシューティング](https://github.com/otty375/weather-forecast/wiki/Spring-&-Spring-Boot-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3-%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)

***
## 演習0 SPRING INITIALIZRで最小限のプロジェクトを始めよう

まず演習に入る準備として、SpringBootのプロジェクトを始める時はどうすればいいの？というところからスタートします。

SPRING INITIALIZRというWebサイトから最小限のSpringBootプロジェクトをダウンロードできます。

実際にダウンロードして、SpringBootのプロジェクトがどのような構成になっているか確認しましょう！

***
### 演習0-1 プロジェクトのダウンロードとインポートをしよう
以下のURLを開いてください。

https://start.spring.io/

以下のようなページとなっています。

<img width="1261" alt="2019-02-21 19 19 21" src="https://user-images.githubusercontent.com/29173876/53161648-b8896e80-360d-11e9-9c65-1dd09a692d38.png">

このページでビルドツールや言語やSpringBootのバーションを選択できます。

またパッケージ名や依存パッケージの選択もできます。

ページ下部の`Switch to the full version.`リンクを押すと以下のような画面が表示され詳細な設定を追加することができます。

<img width="1174" alt="2019-02-21 19 19 42" src="https://user-images.githubusercontent.com/29173876/53161649-b8896e80-360d-11e9-8779-947e23e037ca.png">

今回はデフォルトの設定のままで構いませんので、`Generate Project`を押してダウンロードしましょう。

`demo.zip`というファイルがダウンロードされます。

`demo.zip`を任意の場所で解凍して下さい。`demo`フォルダが生成されます。

IntelliJ IDEAで`demo`フォルダをMavenプロジェクトとしてインポートして下さい。

インポートの方法は以下を参考にしてください。ただし手順4.の`Search for projects recursively`のチェックは無くて構いません。

[Spring & Spring Boot ハンズオン 事前準備ページ](https://github.com/otty375/weather-forecast/wiki/Spring-&-Spring-Boot-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3-%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99%E3%83%9A%E3%83%BC%E3%82%B8)

***
### 演習0-2 プロジェクトの内容物を確認しよう

IntelliJで`demo`フォルダを開き、内容物を確認していきます。

- mvnw, mvnw.cmd
  - Maven Wrapper
  - そもそもMavenとは？
    - Javaのプロジェクト管理ツールです。テストやコンパイルやjarの生成など行ってくれます
  - 端末にMavenがインストールされていなくてもMavenコマンドが実行できます
  - 参考： Maven以外にgradleというツールを使用することもあります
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
      - 実行可能クラスの目印になる`main()`メソッドを探します
      - クラスパスにある全てのjarたちを一つのjarにまとめてビルドします
- src/main/java/com/example/demo/DemoApplication.java
  - アプリケーションのエントリーポイントです
  - @SpringBootApplicationアノテーションの中身を見てみよう
    - IntelliJで`右クリック - Go To - Declaration`
      - Macはcommandを押しながらクリックでも飛べます
    - @EnableAutoConfiguration
      - SpringBootが必要な設定を自動で読み込んでくれます
    - @SpringBootConfiguration
      - SpringBootのConfigファイルの目印
      - 中身をたどっていくと@Configurationが出てきます
    - @ComponentScan
      - Springはこの目印があるクラスを起点にしてBeanを探していきます

> 講義資料の対応ページ： [Spring Boot Starter](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=55)、[Auto Configuration](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=53)、[DIコンテナ登録の流れ（コンポーネントスキャン）](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=24)

***
## 演習1 weather-forecastアプリケーションの実装を始めよう

ここからはweather-forecastアプリケーションの実装を始めます。

今回のアプリケーションは、指定された都道府県の天気予報を表示するWebアプリケーションです。

天気予報の情報取得には以下の「お天気Webサービス」を利用しています。

http://weather.livedoor.com/weather_hacks/webservice

上記サービスから取得した情報を成形して表示します。

今回のアプリケーションのシーケンス図は以下の通りです。

<img width="800" alt="2019-02-24 16 49 41" src="https://user-images.githubusercontent.com/29173876/53296540-3dfe6000-3854-11e9-8d10-b1189d696420.png">

この流れを頭に入れつつアプリケーションの実装を始めていきましょう！

***
### 演習1-1 Mavenの設定にspring-boot-starter-webを追加しよう
ここからは`weather-forecast-handson`フォルダ配下のファイルを編集していきます。

IntelliJ IDEAでMavenプロジェクトとして開いて下さい。

`weather-forecast-handson/pom.xml`を開いて下さい。

このファイルにWebアプリケーションを作るために必要なStarterを追加します。

`<dependencies> ~ </dependencies>`の間に以下の設定をコピー＆ペーストして下さい。

```
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

> 講義資料の対応ページ： [今回使用するStarter](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=56)

参考：

`pom.xml`の自動インポート設定をONにすると、`pom.xml`を修正するだけで自動でパッケージをインストールしてくれます。

`pom.xml`を初めて修正した時に画面右下に以下のようなポップアップが表示されますので`Enable Auto-import`をクリックしてください。

<img width="401" alt="2019-02-16 16 27 38" src="https://user-images.githubusercontent.com/29173876/53162960-70b81680-3610-11e9-86db-6650db56fbef.png">

もしポップアップを閉じてしまった場合などは以下の手順で設定してください。

1. `IntelliJ IDEA -> Preferences...`をクリックしてください。

<img width="188" alt="2019-02-21 19 44 38" src="https://user-images.githubusercontent.com/29173876/53163331-2be0af80-3611-11e9-8cc7-d672326345e1.png">

2. 左側のリストから`Build, Execution, Deployment -> Build Tools -> Maven -> Importing`を開き、右側上部の`Import Maven projects automatically`にチェックを入れて`Apply`をクリックした後に`OK`としてください。

<img width="700" alt="2019-02-21 19 42 18" src="https://user-images.githubusercontent.com/29173876/53163329-2b481900-3611-11e9-9249-2f2aaebade70.png">


***
### 演習1-2 他のMavenの設定を確認しよう（編集不要）

引き続き`pom.xml`を見てください。

`<dependencies> ~ </dependencies>`の間に設定されている依存関係を確認してください。

`spring-boot-starter`, `spring-boot-starter-test`は演習0で出てきたものです。

`lombok`はSpringとは別のライブラリで、getterメソッドやsetterメソッドなどを書く手間を省略するために設定してあります。

`spring-boot-starter-thymeleaf`はSpringBootのライブラリで、ビューテンプレートのThymeleafを使うために設定してあります。

以上で演習1のMavenの設定は終了です。

***
## 演習2 使用するリソースを確認しよう

ここからはJavaのコードを修正していきます。

***
### 演習2-1 天気予報リソースクラスを確認しよう（編集不要）
以下のファイルを開いて下さい。

`src/main/java/com/example/weatherforecast/resource/WeatherForecast.java`

このクラスは外部の天気予報APIのレスポンスリソースです。

参考：

詳細な仕様を知りたい場合は以下のサイトを参照して下さい。

http://weather.livedoor.com/weather_hacks/webservice

***
### 演習2-2 lombokのアノテーションを確認しよう（編集不要）
クラスにlombokライブラリの`@Getter`アノテーションがついていることを確認して下さい。

このアノテーションをつけるとフィールドのgetterメソッドを自動で生成してくれます。

今回のようにフィールドが多い場合などにコード量を削減できます。

以上で演習2の天気予報リソースクラスの確認は終了です。

***
## 演習3 コントローラ層を作成しよう

ここからはコントローラ層の実装をしていきます。

***
### 演習3-1 コントローラのBean定義をしよう
以下のファイルを開いて下さい。

`src/main/java/com/example/weatherforecast/controller/WeatherForecastController.java`

このクラスが今回のアプリケーションのコントローラクラスになります。

このクラスにはアノテーションベースのBean定義を行います。

このクラスがBean定義してほしいクラスだとわかるように、`@Controller`アノテーションを付与して下さい。

> 講義資料の対応ページ：[アノテーションベースのBean定義](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=21)、[Controllerとは](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=41)

***
### 演習3-2 リクエストマッピングの設定をしよう

`WeatherForecastController`クラスの`getWeather`メソッドを確認して下さい。

`/weather`というURLに`GET`メソッドでリクエストが来た時にこのメソッドの処理に入るようにしたいため、

`getWeather`メソッドに`@GetMapping(value = "/weather")`アノテーションをつけて下さい。

> 講義資料の対応ページ： [RequestMapping](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=42)

参考：

`@GetMapping`アノテーションが赤字でエラーになる場合は`pom.xml`の自動インポートがOFFになっています。

その場合「演習1-1 Mavenの設定にspring-boot-starter-webを追加しよう」の「参考」の手順2.を参照してONにしてください。

***
### 演習3-3 リクエストパラメータの設定をしよう

今回のアプリケーションではリクエストパラメータとして`city={都道府県をローマ字で指定}`を設定します。

cityパラメータが省略された時は東京の天気を取得することにしたいため、

`getWeather`メソッドの第二引数の`String city`の前に以下の設定を追加してください。
```
@RequestParam(name = "city", defaultValue = "tokyo")
```

以上で演習3のコントローラ層の作成は終了です。

***
## 演習4 サービス層のJava Configファイルを作成しよう

ここからはサービス層を実装していきます。

***
### 演習4-1 Java Configファイルの設定をしよう
以下のファイルを開いて下さい。

`src/main/java/com/example/weatherforecast/service/ServiceConfiguration.java`

サービス層で使いたいクラスをJava ConfigベースでBean定義します。

`ServiceConfiguration`クラスはそのConfigファイルとして使用します。

`ServiceConfiguration`クラスがConfigファイルであることの目印として`@Configuration`アノテーションを付けて下さい。

> 講義資料の対応ページ： [Java ConfigベースのBean定義](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=20)

***
### 演習4-2 RestTemplateのBean定義をしよう

今回はSpringのRestTemplateクラスをBean定義します。

ServiceConfigurationクラスの`restTemplate`メソッドを確認してください。

Bean登録したいRestTemplateというクラスをnewして返しています。

Bean定義したいものだとわかるよう、restTemplateメソッドに`@Bean`アノテーションを付けてください。

> 講義資料の対応ページ： [Java ConfigベースのBean定義](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=20)

参考：
RestTemplateとはREST APIを呼び出すためのHTTPクライアントクラスです。

今回は外部の天気予報APIを呼び出すために使用します。

以上で演習4のサービス層のJava Configファイル作成は終了です。

***
## 演習5 サービス層を作成してインジェクションしよう

引き続きサービス層の実装をしていきます。

***
### 演習5-1 サービスのBean定義をしよう
以下のファイルを開いてください。

`src/main/java/com/example/weatherforecast/service/WeatherForecastServiceImpl.java`

このクラスが今回のアプリケーションのサービスクラスです。

このクラスにはアノテーションベースのBean定義を行います。

Bean定義したいクラスだとわかるように`@Service`アノテーションを付与して下さい。

> 講義資料の対応ページ：[アノテーションベースのBean定義](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=21)

***
### 演習5-2 メソッドの処理を確認しよう（編集不要）

`getWeather`メソッドの処理を確認してください。

リクエストパラメータから地域のIdを取得した後、

外部の天気予報APIを叩くためにrestTemplateの`getForObject`メソッドを呼び出しています。

`getForObject`メソッドでは第一引数にURLを、第二引数にレスポンスのJavaオブジェクトを、第三引数にURLのテンプレート部分に代入する変数を指定しています。

***
### 演習5-3 RestTemplateをコンストラクタインジェクションしよう

サービスクラスではRestTemplateを使用したいので、サービスクラスにRestTemplateをインジェクションしましょう。

`WeatherForecastServiceImpl`クラスのフィールドに以下をコピー＆ペーストします。
```
private final RestTemplate restTemplate;
```

サービスクラスのコンストラクタを作成し、コンストラクタインジェクションの設定をしましょう。

以下のコードを`WeatherForecastServiceImpl`クラス内にコピー＆ペーストしてください。

今回はコンストラクタは一つなので`@Autowired`アノテーションは省略可能ですが、インジェクションしていることをわかりやすくするために付けています。
```
@Autowired
public WeatherForecastServiceImpl(RestTemplate restTemplate) {
    this.restTemplate = restTemplate;
}
```

> 講義資料の対応ページ：[コンストラクタインジェクション](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=31)

以上で演習5のサービス層の作成とインジェクションは終了です。

***
## 演習6 コントローラ層にサービス層をインジェクションしよう

ここからはコントローラ層でサービス層を利用するための実装をします。

***
### 演習6-1 WeatherForecastServiceをコンストラクタインジェクションしよう

再度`WeatherForecastController`クラスを開いてください。

`src/main/java/com/example/weatherforecast/controller/WeatherForecastController.java`

コントローラクラスではWeatherForecastServiceを使用したいので、コントローラクラスにWeatherForecastServiceをインジェクションしましょう。

WeatherForecastControllerクラスのフィールドに以下をコピー＆ペーストします。
```
private final WeatherForecastService weatherForecastService;
```

コントローラクラスのコンストラクタを作成し、コンストラクタインジェクションの設定をしましょう。

以下のコードを`WeatherForecastController`クラス内にコピー＆ペーストしてください。

今回はコンストラクタは一つなので@Autowiredアノテーションは省略可能ですが、インジェクションしていることをわかりやすくするために付与します。
```
@Autowired
public WeatherForecastController(WeatherForecastService weatherForecastService) {
    this.weatherForecastService = weatherForecastService;
}
```

> 講義資料の対応ページ：[コンストラクタインジェクション](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=31)

参考：
コントローラクラスでフィールドとして持つのは`WeatherForecastServiceImpl`クラスではなく`WeatherForecastService`インターフェースとしています。

実装クラスではなくインターフェースにすることで、以下のようなメリットがあります。

- 実装クラスの変更がコントローラクラスに与える影響を最小限にすることができる
- 実装クラスが未完成でもコントローラクラスのテスト用にWeatherForecastServiceインターフェースを実装したクラスを用意してコントローラクラスのテストを先に書くことができる

以上で演習6のコントローラクラスにサービスクラスをインジェクションする実装は終了です。

***
## 演習7 コントローラ層からビュー層への受け渡しを確認しよう

ここからはコントローラ層で処理した結果がビュー層へどう受け渡されているかを確認します。

***
### 演習7-1 コントローラ層でModelに情報を詰めていることを確認しよう（編集不要）

引き続き`WeatherForecastController`クラスを見てください。

`src/main/java/com/example/weatherforecast/controller/WeatherForecastController.java`

`getWeather`メソッドの中でサービスクラスを呼び出した後に以下の処理があることを確認してください。

```
model.addAttribute("title", weatherForecast.getTitle());
model.addAttribute("forecasts", weatherForecast.getForecasts());
```

`model`とはこのあとの演習で出てくる、ビューテンプレートにデータを受け渡すために使用されるものです。

`addAttribute`メソッドの第一引数が渡したいデータの名前, 第二引数が渡したいデータになります。

`"title"`に設定している`weatherForecast.getTitle()`は文字列です。

`"forecasts"`に設定している`weatherForecast.getForecasts()`はForecastオブジェクトのListです。

このように単純な文字列だけでなくオブジェクトを渡すことができます。

このあとビューを確認するときにも`title`と`forecasts`というデータ名が出てきます。

> 講義資料の対応ページ：[Modelとは](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=43)、[Modelの流れの図①](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=45)


***
### 演習7-2 コントローラ層でビュー名を返していることを確認しよう（編集不要）

引き続き`WeatherForecastController`クラスを見てください。

`model`へのデータのセット処理を呼び出した後に以下の処理があることを確認してください。

```
return "weather";
```

ここでリターンしている文字列はビュー名です。

リターンした後、Spring MVCの`ViewResolver`によってビューの完全パスが解決されてファイルの配置場所を特定することができます。

今回の場合はデフォルトで`src/main/resources/templates`フォルダ配下にあるhtmlファイルのうちビュー名が一致するものが該当します。

> 講義資料の対応ページ：[SpringMVCの内部処理](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=38)

***
### 演習7-3 ビュー名に対応したHTMLファイルを確認しよう（編集不要）

それでは今回使うビューの中身を確認しましょう。

以下のファイルを見てください。

`src/main/resources/templates/weather.html`

中身はhtmlファイルですが、Thymeleafの記法が含まれていますので次に説明します。

***
### 演習7-4 Thymeleafで値の表示の確認をしよう（編集不要）

Thymeleafで文字列を表示している部分の説明をします。

以下のh1タグを見てください。
```
<h1 th:text="${title}"></h1>
```

`th:text="${title}"`は今回使用しているThymeleafの記法です。

`${title}`の部分は先ほどコントローラクラスでmodelに設定したデータの名前と対応しています。

```
// WeatherForecastControllerクラスでmodelに値をセットしている部分
model.addAttribute("title", weatherForecast.getTitle());
```

実際にブラウザに表示される時のhtmlは以下のようになります。

```
<h1>東京都 東京 の天気</h1>
```

> 講義資料の対応ページ：[Modelの流れの図②](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=46)、[Modelの流れの図③](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=47)

***
### 演習7-5 Thymeleafでオブジェクトの表示の確認をしよう（編集不要）

次にオブジェクトを処理して表示している部分の説明をします。

以下のtableタグ内の一部を見てください。
```
<table>
...(略)...
    <tr th:each="forecast : ${forecasts}" th:object="${forecast}">
        <td th:text="*{date}"></td>
        <td th:text="*{telop}"></td>
        <td><img th:src="*{image.url}"></td>
    </tr>
</table>
```

`th:each="forecast : ${forecasts}" th:object="${forecast}`は今回使用しているThymeleafの記法です。

`${forecasts}`の部分は先ほどコントローラクラスでmodelに設定したデータの名前と対応しています。

```
// WeatherForecastControllerクラスでmodelに値をセットしている部分
model.addAttribute("forecasts", weatherForecast.getForecasts());
```

`th:each="forecast : ${forecasts}"`の部分でコントローラから渡ってきたForecastオブジェクトの配列のループ処理を行っています。

それに続く`th:object="${forecast}`の記載は、ループ処理で取り出したtdタグでdateやtelopなどを取り出すときの記述量を省略するための記載です。

このように記載することで、Forecastオブジェクトのdateフィールドやtelopフィールドにアクセスする記述を以下のようにすることができます。

```
<td th:text="*{date}"></td>
<td th:text="*{telop}"></td>
<td><img th:src="*{image.url}"></td>
```

参考：
Thymeleafについて詳しく知りたい場合は公式ページをご覧ください。
https://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf_ja.html

以上で演習7のコントローラからビューへの受け渡しの確認は終了です。

***
## 演習8 例外ハンドリングを設定

ここまでの演習で正常処理の実装が一通り終わりました。

ここからは異常系として、cityパラメータに適当な文字列を入力された時に何かしらのエラーを返す処理を実装します。

***
### 演習8-1 例外をスローしている処理を確認しよう（編集不要）

以下のファイルを開いてください。

`src/main/java/com/example/weatherforecast/resource/CityEnum.java`

このEnumでは都道府県の県庁所在地のID番号を紐付けています。

このEnumの`getCity`メソッドを見てください。

引数で渡された地域が存在しない場合は`CityNotFoundException`という例外をスローしていることを確認してください。

***
### 演習8-2 コントローラ層で例外をハンドリングしてみよう

CityEnumでスローされた例外をコントローラクラスでハンドリングする設定を追加します。

再度`WeatherForecastController`クラスを開いてください。

`src/main/java/com/example/weatherforecast/controller/WeatherForecastController.java`

クラス内の`handleError`メソッドを確認してください。

このメソッドは`error`というビュー名を返すだけのメソッドです。

今回はコントローラ層からビュー層にデータの受け渡しはしないため、`model`に値をセットする処理はありません。

このメソッドで`CityNotFoundException`をハンドリングしたいため、`handleError`メソッドに以下のアノテーションを付けてください。
```
@ExceptionHandler({CityNotFoundException.class})
```

***
### 演習8-3 例外が起きたときのビューを確認しよう（編集不要）

`CityNotFoundException`が起きた時のビューを確認しましょう。

以下のファイルを開いてください。

`src/main/resources/templates/error.html`

このhtmlファイルではデータの埋め込みは行わないため、単純なhtmlファイルとなっています。

以上で演習8の例外ハンドリング設定は終了です。

***
## 演習9 アプリケーションを実行してみよう

ここまでで一通りの実装が終わりました。

最後に必要な設定をして、実際にアプリケーションを実行してみましょう。

***
### 演習9-1 エントリーポイントにSpringBootの設定をしよう

以下のファイルを開いてください。

`src/main/java/com/example/weatherforecast/WeatherForecastApplication.java`

ここにある`main`メソッドがエントリーポイントとなります。

`WeatherForecastApplication`クラスに`@SpringBootApplication`を付けましょう。

`@SpringBootApplication`は演習0で出てきた通り`@EnableAutoConfiguration`などの様々なアノテーションをまとめたものです。

> 講義資料の対応ページ：[Auto Configuration](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=53)

***
### 演習9-2 アプリケーションを起動しよう

ここまで来たら全てのコンパイルエラーが解消されてアプリケーションが実行できる状態です。

実際にアプリケーションを起動してみましょう！

IntelliJから起動する場合：

メニューの`Run - Run WeatherForecastApplication`を選択するか、

`WeatherForecastApplication`クラスの左にある緑色の三角マークをクリックしてください。

ターミナル等から起動する場合：

`weather-forecast-handson`フォルダに移動して以下のコマンドを実行してください。
```
./mvnw spring-boot:run
```

どちらの場合も、コンソール画面に以下のようなログが出ることを確認してください。

ログの詳細は最後に説明します。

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
ターミナル等から起動する場合で使用した`./mvnw spring-boot:run`コマンドは以下の2つのコマンドと同等です。
```
./mvnw package
java -jar target/weather-forecast-0.0.1-SNAPSHOT.jar
```

`./mvnw package`はMavenコマンドの一つで、プロジェクトのビルドを行いjarファイルを生成してくれます。

ビルド生成物はtargetフォルダに生成されます。

`java -jar target/weather-forecast-0.0.1-SNAPSHOT.jar`でjarファイルを起動しています。

jarの生成と実行をまとめたものが`./mvnw spring-boot:run`コマンドなります。

***
### 演習9-3 アプリケーションを画面で確認しよう

アプリケーションの起動に成功したら、ブラウザから以下のURLにアクセスしてください。

```
http://localhost:8080/weather
```

以下のような画面が表示されればOKです！

<img width="413" alt="2019-02-16 15 55 37" src="https://user-images.githubusercontent.com/29173876/52895864-8fc73a80-3203-11e9-849f-2a00aca55661.png">

***
### 演習9-4 リクエストパラメータを設定した時の動作を確認しよう

リクエストパラメータを変えることで地域を選択できるように実装しました。

以下のようにcityパラメータに適当な都道府県名を指定してアクセスしてください。
```
http://localhost:8080/weather?city=kanagawa
```

指定した都道府県の画面が表示されればOKです！

***
### 演習9-5 エラーが起きた時の動作を確認しよう

リクエストパラメータで都道府県以外の文字列が指定された時はエラーページに遷移するように実装しました。

以下のようにcityパラメータに適当な文字列を指定してアクセスしてください。
```
http://localhost:8080/weather?city=hoge
```

`対応していない地域が指定されました。`という画面が表示されればOKです！

***
### 演習9-6 アプリケーションの起動ログを見てみよう

最後にブラウザではなくコンソールにうつり、アプリケーションのログをみてみましょう。

アプリケーションのログを起動ログを見ると、組み込みTomcatやWebApplicationContext(Webアプリケーション用のDIコンテナ)が初期化されていることがわかります。

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.2.RELEASE)

2019-02-18 21:59:10.044  INFO 931 --- [           main] c.e.w.WeatherForecastApplication         : Starting WeatherForecastApplication v0.0.1-SNAPSHOT on xxx.local with PID 931 (/Users/xxx/project/workspace/weather-forecast/weather-forecast-handson/target/weather-forecast-handson-0.0.1-SNAPSHOT.jar started by xxx in /Users/xxx/project/workspace/weather-forecast/weather-forecast-handson)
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


また、ブラウザからアクセスした時にSpring MVCのDispatcherServlet(フロントコントローラ)が初期化されるログが出力されます。

```
2019-02-18 22:03:28.619  INFO 931 --- [nio-8080-exec-3] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2019-02-18 22:03:28.619  INFO 931 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2019-02-18 22:03:28.629  INFO 931 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Completed initialization in 10 ms
```

> 講義資料の対応ページ：[Stand-alone Application](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=58)、[DIコンテナ登録の図①（ApplicationContext）](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=25)、[SpringMVCの図（DispatcherServlet）](https://speakerdeck.com/otty375/spring-and-spring-boot-for-beginner?slide=37)

***
### 演習9-7 アプリケーションを終了しよう

動作確認が終わったらアプリケーションを終了させましょう。

IntelliJで終了する場合は、起動ログの左のメニューの赤い四角をクリックします。

ターミナル等から終了する場合は`control + c`です。

参考：
アプリケーションを終了しないまま再度起動しようとした場合などはエラーが発生します。

動作確認が終わったらこまめに終了することをおすすめします。

***
## 以上で演習は終了です。お疲れ様でした！

時間に余裕がある場合は、資料を読み返して復習したり以下の追加演習を行ったりしてみてください。

[Spring & Spring Boot ハンズオン 追加演習ページ](
https://github.com/otty375/weather-forecast/wiki/Spring-&-Spring-Boot-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3-%E8%BF%BD%E5%8A%A0%E6%BC%94%E7%BF%92%E3%83%9A%E3%83%BC%E3%82%B8)