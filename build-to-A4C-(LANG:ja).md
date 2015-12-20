This page is Japanese language.
# OUTLINE
## 基本的な作業の流れ
* https://github.com/alien4cloud/alien4cloud/blob/develop/README.md
* インストールするもの
 * JDK 7
 * Maven
 * Ruby
 * Python
 * Node.js
 * bower
 * grunt
 * compass

# Linux
## CentOS 6
* この手順を行ったOSのバージョン情報
```
$ uname -r
2.6.32-573.8.1.el6.x86_64
```
* OSはアップデートしておく。
* 以降の作業は断りがない限り、管理者権限で行うこと。
```
$ yum update
```
### JDK7のインストール
```
$ yum install java-1.7.0-openjdk-devel
```
### Maven のインストール
* Mavenをhttp://maven.apache.org/download.html からダウンロードする。
```
$ wget http://ftp.meisei-u.ac.jp/mirror/apache/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
```
* インストール(/opt配下にて、tar の展開)
```
$ cd /opt/
$ tar xzvf ~/apache-maven-3.3.9-bin.tar.gz
```
* 環境設定
 * Maven を利用するアカウントのホームディレクトリの.bash_profile ファイルに以下を追記。
```sh:.bash_profile
export M3_HOME=/opt/apache-maven-3.3.9
M3=$M3_HOME/bin
export PATH=$M3:$PATH
```
* 以下で環境変数を読み込む

`$ source ~/.bash_profile`

* 確認

`$ mvn --version`

* 以上、参考URL http://weblabo.oscasierra.net/install-maven-32-redhat/

### Ruby, Python
* Ruby のインストール
```
yum install ruby
yum install ruby-devel
```
* Python はデフォルトで入っているものを使う
```
$ python -V
Python 2.6.6
```
### Node.js, npm のインストール
```
$ rpm -ivh http://ftp.iij.ad.jp/pub/linux/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
$ yum -y install nodejs npm --enablerepo=epe
```
### Bower, Grunt のインストール
```
npm install -g bower
npm -g install grunt-cli
```
### compassのインストール
```
$ gem install compass
$ npm install grunt-contrib-compass --save-dev
```
## Build
* ビルドを行うユーザにて実施する
```
$ git clone https://github.com/san-tak/alien4cloud.git
$ cd alien4cloud
$ mvn clean install -Dmaven.wagon.http.ssl.insecure=true -Dmaven.wagon.http.ssl.allowall=true
``` 

TIPS -> [[if build error]]

## Run
```
$ cd alien4cloud-ui/target/
$ java -XX:MaxPermSize=512m -jar alien4cloud-ui-VERSION-standalone.war --spring.profiles.active=security-demo
```
http://localhost:8088