# Maven

# 概要

Javaプロジェクトのビルドツール。
プロジェクトの理解が容易となることを理念としており、統一したビルドシステムを提供している為、mavenを採用しているプロジェクトではディレクトリ構造やビルド方法が基本的に共通している。

# Docs

- [official documentation](https://maven.apache.org/guides/)
- [TECHSCORE Maven](http://www.techscore.com/tech/Java/ApacheJakarta/Maven/index/)

# Components

## ビルドフェイズ

フェイズとはプロジェクトをビルドする上での各ステップのこと。

[build lifecycle basics](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Build_Lifecycle_Basics)

基本的には以下のフェイズから成る。

- validate
- compile
- test
- package
- verify
- install
- deploy

installフェイズを実行すると、それまでのデフォルトのフェイズが、installフェイズを含めて順に実行される。
各ビルドフェイズは複数のゴール（pluginが提供する機能）から成る。

## プラグイン

[Available Plugins](https://maven.apache.org/plugins/index.html)

Mavenはプラグイン実行のフレームワークと見なせ、すべてのタスクはプラグインによって行われる。

### Core Plugins

- clean: Clean up after the build
- compiler: Compiles Java sources
- deploy: Deploy the built artifact to the remote repository
- failsafe: Run the JUnit integration tests in an isolated class loaders
- install: Install the built artifact into the local repository
- resources: copy the resources to the output directory for including in the JAR
- site: Generate a site for the current project
- surefire: Run the JUnit unit tests in an isolated classloader
- verifier: Useful for integration tests = verifies the existence of certain conditions

## pom.xml

プロジェクトに関する情報を持つ重要なファイルで、例えば、プロジェクトのビルドに関する情報や、依存するライブラリの情報、プラグインの設定などが含まれる。

# Notes, Tips

## 基本のビルド

```
$ mvn clean install
```

## テストをスキップしてビルド

テストの実行のみスキップ

```
$ mvn install -DskipTests=true
```

## javadoc・siteの生成

```
$ mvn javadoc:javadoc
$ mvn site
```

## 標準ディレクトリ構成

[standard directory layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)

- src/main/java	作成するアプリケーション/ライブラリのソースコード。
- src/main/resources	作成するアプリケーション/ライブラリのリソース。
- src/main/filters	リソースに適用するフィルタ。
- src/config	設定ファイル。
- src/main/webapp	Web アプリケーションに必要なソース。
- src/test　テスト
- src/it　結合テスト
- src/assembly	アセンブリ記述子。 配布用ファイル (zip や tar.gz など) の作成に関する情報です。
- src/site	サイトの作成に必要なファイル。
- LICENSE.txt	プロジェクトのライセンスを記述したファイル。
- NOTICE.txt　プロジェクトについてのお知らせやプロジェクトが依存するライブラリに必要なものを記述したファイル。
- README.txt	プロジェクトの説明を記述したファイル。

