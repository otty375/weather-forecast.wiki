# Spring & Spring Boot ハンズオン 演習ページ

## 演習0 spring initializrで最小限のプロジェクトを始めよう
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
  - 端末にMavenをインストールしなくても実行できる
  - (Tips)Maven以外にもgradleというツールがあります
- pom.xml
  - Mavenの設定ファイル
  - dependencies：依存パッケージを設定するところ
    - spring-boot-starter
      - Spring Bootを使うためのstarter
    - spring-boot-starter-test
      - Spring Boot Testを使うためのstarter
  - build：ビルドの設定をするところ
    - spring-boot-maven-plugin
      - 実行可能クラスの目印になるpublic static void main()メソッドを探す
      - クラスパスにある全てのjarたちを一つのjarにまとめてビルドする
- src/main/java/com/example/demo/DemoApplication.java
  - アプリケーションのエントリーポイント
  - @SpringBootApplicationアノテーションの中身を見てみよう
    - Mac: commandを押しながらクリック

# TODO windows

## 演習1 weather-forecastプロジェクトを実装していこう

### 演習1-1 Mavenの設定を追加しよう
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

### 演習1-2 Mavenの設定を確認しよう
`<dependencies> ~ </dependencies>`の間に`spring-boot-starter-thymeleaf`と`lombok`が設定済みであることを確認して下さい。

`spring-boot-starter-thymeleaf`はSpringBootのライブラリで、ViewテンプレートのThymeleafを使うために設定してあります。

`lombok`はSpringとは関係のないライブラリで、getterメソッドやsetterメソッドなどを書く手間を省略するために設定してあります。

## 演習3 リソースの作成
- 作成済みの物を見てもらう
- lombokの@Getterの説明
## 演習4 コントローラ層の作成
- （穴埋め）@Controller の説明
- （穴埋め）@RequestMapping の説明
- （穴埋め）@RequestParam の説明
## 演習5サービス層のconfiguration作成
- （穴埋め）RestTemplateのbean化
## 演習6 サービス層の作成
- （穴埋め）@Component の説明
- RestTemplateの説明
- （穴埋め）RestTemplateをDIさせる
- （穴埋め）コントローラ層にサービス層のinterfaceをDIさせる
## 演習7 ビュー層の説明
- Thymeleafの簡単な説明
- コントローラ層でreturnしてるビューとhtmlファイルとを照らし合わせて説明
## 演習8 アプリケーションの実行
- （穴埋め）@SpringBootApplication の説明
- ./mvnw spring-boot:run
  - やっていることは、mvnw package & java -jar hogehoge.jar
- 起動ログなど説明できたらする
## 演習8 例外ハンドリング
- （穴埋め）コントローラ層の@ExceptionHandlerの説明