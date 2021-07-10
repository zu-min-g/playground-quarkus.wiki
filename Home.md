Welcome to the playground-quarkus wiki!

# 構築時の手順

## main プロジェクト作成

https://code.quarkus.io/?g=com.zu_min.playground.quarkus&a=main&e=hibernate-reactive-panache&e=resteasy-reactive-jackson&e=redis-client&e=logging-json&e=reactive-pg-client&e=smallrye-fault-tolerance

zip を展開

mvnw 系を削除。バイナリファイル（.jar）を管理化に入れたくないため。手元の mvn を使う。

* mvnw
* mvnw.cmd
* .mvn/wrapper/maven-wrapper.properties
* .mvn/wrapper/MavenWrapperDownloader.java

パッケージ名にアンダースコアが入っているとドットに変換されてしまうので修正
https://github.com/quarkusio/quarkus/issues/14435

* × com/zu/min
* ○ com/zu_min

test コード側も忘れずに修正

以下で動作確認

```
mvn compile quarkus:dev
```

## ミドルウェアを立てる

```
docker-compose up -d
```

application.properties を設定

## classic プロジェクト作成

https://code.quarkus.io/?g=com.zu_min.playground.quarkus&a=classic&e=resteasy-jackson&e=hibernate-orm-panache&e=jdbc-postgresql&e=redis-client&e=logging-json&e=smallrye-fault-tolerance

reactive じゃない方も作っておく

main と同様に修正

## 拡張を作成

https://ja.quarkus.io/guides/building-my-first-extension

PowerShell なので引用符で囲んで \ は ` に置き換え： [置き換え方](https://www.zu-min.com/archives/1290)

```powershell
mvn "io.quarkus:quarkus-maven-plugin:2.0.1.Final:create-extension" -N `
    "-DgroupId=com.zu_min.playground.quarkus" `
    -DextensionId=extension `
    -DwithoutTests
```

拡張は入力したグループIDを尊重してくれる

拡張機能の名称を変更 `extension/deployment/src/main/java/com/zu_min/playground/quarkus/extension/deployment/ExtensionProcessor.java`

```java
class ExtensionProcessor {

    private static final String FEATURE = "my-extension";

    // ...
}
```

## gitignore をまとめる

自動生成された gitignore をルートフォルダに移動。

## pom.xml を整理

ルートフォルダに pom.xml を追加して、そこをプロジェクトルートとして設定。
重複している設定をまとめる。