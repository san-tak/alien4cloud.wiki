ビルド環境のgit リポジトリをcloneし直したら、`calm-yeoman-maven-plugin:1.0.3:package (default) @ alien4cloud-ui` のビルドでエラーとなった。

```
grunt build --no-color: Process exited with an error: 6

```

たぶん、以前`alien4cloud-ui-1.1.0-SM7`でビルドしていた情報が、`~/.m2/`配下に残っていて、`alien4cloud-ui-1.1.0-SM9`でビルドできなかったと思われる。

回避策：
いったんビルドしていた版をチェックアウトしてビルド後、最新へチェックアウトし直すと解決する。

```
git checkout 1.1.0-SM7
mvn clean install
git checkout features/locale-ja-jp
mvn clean install
```