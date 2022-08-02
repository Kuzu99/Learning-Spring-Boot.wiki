# 概要
1. 新規プロジェクトの構築
1. ローカルリポジトリーの作成
1. リモートリポジトリの作成
1. init Commit
1. GitHubで確認したら完成

# 1. 新規プロジェクトの構築
- ファイル→新規→その他から、Spring スターター・プロジェクト（Spring Initializr）をクリック
**今回の構成**
- プロジェクト
  - 名前: spring-boot1
  - Maven Project
  - java 17
- 依存関係
  - Spring Boot DevTools (Spring Bootの開発ツール)
  - Thymeleaf (Spring Bootで、標準的に使われているHTMLのテンプレート・エンジン)
  - Spring Web (Webアプリケーションを作るために必要)

# 2. ローカルリポジトリーの作成
1. 右クリック→チーム→プロジェクトの共用を選択します。
1. リポジトリータイプはgitを選択
1. リポジトリーの作成を選択

# 3. リモートリポジトリの作成
1. あらかじめGitHubでリポジトリを作成しておきます。.gitへのパスもコピーしておきます。
1. Eclipse右上にある「パースペクティブを開く」というヘルプが表示される、ウィンドウに黄色で＋が書かれたようなアイコンをクリックしてGitを選択します。
1. Gitリポジトリのウィンドウから「リモート」を右クリック→リモートの作成を選択します。
1. 新規リモートの名前にoriginを設定して、フェッチ構成にしてokを押します。
1. URIに`1.`で作成したリモートリポジトリのURIを設定し、保管とフェッチを選択します。

# 4. init Commit
1. Gitステージングウィンドウから記載されているすべてのファイルをaddします。（.gitignoreはelipseがやってくれてる）
1. コミットメッセージを記載してコミット＆プッシュします。

# 5. GitHubで確認したら完成！

# 参考
- [Spring Boot解説第8回(開発環境編：EclipseプロジェクトのGit管理)](https://qiita.com/TEBASAKI/items/df301fa808f37e6480b6)
- [Spring Boot２入門　基礎から実演まで](https://www.amazon.co.jp/Spring-Boot-2-%E5%85%A5%E9%96%80-%E5%9F%BA%E7%A4%8E%E3%81%8B%E3%82%89%E5%AE%9F%E6%BC%94%E3%81%BE%E3%81%A7-ebook/dp/B0893LQ5KY)

