POMのpropertiesタグに情報を設定し、ゴールにinstall:install-fileを設定し、実行
``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>test.maven.lib.installl</groupId>
  <artifactId>test.maven.lib.installl</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <properties>
    <file>【Jarの絶対パス】</file>
    <groupId>【GroupId】</groupId>
    <artifactId>【ArtifactId】</artifactId>
    <version>【バージョン】</version>
    <packaging>jar</packaging>
    <generatePom>true</generatePom>
  </properties>
</project>
```

# 参考
[[Maven] m2eでローカルリポジトリにライブラリをインストールする方法](https://qiita.com/yoshi389111/items/34d1ceeff000d41ee44e)