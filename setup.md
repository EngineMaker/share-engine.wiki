# 開発環境を作ったときのメモ

```
gh repo clone EngineMaker/share-engine
cd share-engine
```

## バックエンド

#### =====以下関根追記=====
```
cd backend
docker-compose up
```
にて起動後、
```
http://localhost:8000/docs
```
でAPIのローカルお試し実行ができます

#### =====以上関根追記=====

APIとかデータベースがある

- [Docker](https://www.docker.com/)を入れる

### 起動
APサーバーとDBサーバーが入っている
```
docker compose -f backend/docker-compose.yml up
```

http://localhost:8000/api/v1/items がなんらかのレスポンスを返したら起動してる。  
（認証エラーみたいなレスポンスが返ってきました）

### データベースCLI

ちょっとだけ見たい時

```
docker compose -f backend/docker-compose.yml exec db psql -h db -U enginemaker shareengine
```
パスワードを聞かれるので「password」

### データベースGUI
playgroundフォルダの下に「*.sql」というファイルがいくつかあって、そこからSQLを実行することができます(プルリク中…)  
新しくsqlファイルを作って実行することもできます

### APIを直接呼んでみたい
playgroundフォルダの下に「api.rest」というファイルがあって、ここからAPIを呼ぶことができます(プルリク中…)

## フロントエンド

スマホのUIがある

- [Xcode](https://apps.apple.com/jp/app/xcode/id497799835)を入れる
- [Android studio](https://developer.android.com/studio)を入れる

```
cd frontend/ShareEngine
```

### rubyやnodejsを準備する

- 趣味でasdfを使ってますが、そこそこ最近のバージョンが入ればなんでもよさそうです
- 趣味でpnpmを入れてますが、npmやyarnでも大丈夫です

```
asdf plugin add ruby
asdf install ruby latest
asdf local ruby 3.3.0

asdf plugin add nodejs
asdf install nodejs 20.11.0
asdf local nodejs 20.11.0

asdf plugin add pnpm
asdf install pnpm latest
asdf local pnpm 8.15.1
```

### JDKを入れる
JDKが21だと動かなかった…  
趣味でsdkmanを使ってますが、java 17〜20の実行環境が入ればなんでもよいと思います

```
curl -s "https://get.sdkman.io" | bash
sdk install java 17.0.10-amzn
sdk use java 17.0.10-amzn
```

### 必要なライブラリをインストール

```
pnpm i
bundle
```

### iOSのためのあれこれ

cocoapodsを初期化（よくわかってない）

```
bundle exec pod install --project-directory=./ios/
```

### Androidのためのあれこれ

Android sdkのパスを指定する環境変数

```
ANDROID_HOME=$HOME/Library/Android/sdk
PATH=$PATH:$ANDROID_HOME/platform-tools
```

さらにlocal.propertiesでも指定しないといけないらしい

```
echo sdk.dir=$HOME/Library/Android/sdk > android/local.properties
```

### ようやく起動

react nativeの開発環境（？）を起動

```
pnpm start
```

`i` を押すとiPhoneのシミュレータが起動する  
_iPhoneの外枠が表示された後にすごい待たされる_  


`a` を押すとAndroidのシミュレータが起動するらしい  
_私の環境では起動せず、Android Studio上でシミュレータを起動してから `a` ボタンを押したらアプリがインストールされて立ち上がりました。_  


iOS | Android
-- | --
![image](https://github.com/EngineMaker/share-engine/assets/19232182/0488ebdc-cff8-461e-8fbd-7b41f9cacd3c) | ![image](https://github.com/EngineMaker/share-engine/assets/19232182/2ab32506-ecea-4ade-8b24-0093e34ab983)
