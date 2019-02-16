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

キャプチャはる

### 演習0-2 プロジェクトの内容物を確認しよう
- mvnw
  - Maven Wrapper
  - そもそもMavenとは
    - Javaのプロジェクト管理ツール。テストやコンパイルやjarの生成など行ってくれる
  - 端末にMavenをインストールしなくても実行できる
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

## 演習1 ここからは実装済みのプロジェクトを穴埋め形式で実装してもらう
- IDEでMavenプロジェクトとして開く
- mavenビルドの準備
  - IntelliJの自動読み込みをONにpomの変更を自動で読み込むようにすると便利

- （穴埋め）spring-boot-starter-webを追加してもらう
- lombok, thymeleafは既に書いてあって説明だけする
  - maven以外にもgradleでやる方法があるということも触れる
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