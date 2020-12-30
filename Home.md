# maven ビッグサイズファイルをdeployする

"_with_dependency_jar"がついた成果物はファイルサイズが大きいため、surveyorのartivaへはアップロードできません。

そのため、"pom.xml"にデプロイをスキップするように設定し、リリース実行後に成果物を手動でアップロードしてください。

## (1) POMの設定

![POM.xml](uml/mvn.deploy.png) [SRC](uml/mvn.deploy.pu)

```
<project>
  ┗<properties>
　　┗<maven.deploy.skip>true</maven.deploy.skip>
```
