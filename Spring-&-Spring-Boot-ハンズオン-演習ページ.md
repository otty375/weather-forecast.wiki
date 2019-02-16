# Spring & Spring Boot ハンズオン 演習ページ

## 演習1 spring initializerで最小限のプロジェクトを始めるときの説明（画面見せながら説明する）
- 内容物の説明
- mvnw
## 演習2 ここからは実装済みのプロジェクトを穴埋め形式で実装してもらう
- IDEでMavenプロジェクトとして開く
- mavenビルドの準備
  - IntelliJの自動読み込みをONにpomの変更を自動で読み込むようにすると便利
- pom.xmlのdependencies, buildなどの説明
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