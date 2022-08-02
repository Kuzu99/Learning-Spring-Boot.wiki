## 目次
1. Spring Boot アプリケーションの作成
1. コントローラーの作成
1. Thymeleafテンプレートの作成
1. SpringAppricationを実行してlocalhost:8080でHelloWorldの確認

#### 前提
- 環境構築を実施している

# Spring Boot アプリケーションの作成
1. 「ファイル」→「新規」→「Spring スターター・プロジェクト（Spring Initializr）」をクリック
1. 特に変更せず次へをクリック
1. 依存関係で以下をチェックする
  1. Spring Boot DevTools
    - Spring Boot 開発ツール
  1. Thymeleaf
    - タイムリーフ、HTMLテンプレートエンジン
  1. Spring Web
    - Webアプリケーションを作成するのに必要なツール

# コントローラーの作成
1. パッケージ・エクスプローラーから「com.example.demo」を右クリック→「新規」→「クラス」をクリック
1. パッケージ名は `controller` とした。名前は`HelloController`として、以下のように編集する
```
package com.example.demo.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class HelloController {
	@RequestMapping("/")
	public String index() {
		// call hello.html
		return "hello";
	}
}
```

# Thymeleafテンプレートの作成
1. `src/main/resource`の中の`template`を右クリック「新規」→「HTMLファイル」をクリックする
1. ファイル名は`hello.html`として作成して、以下のように編集する
```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<metacharset="UTF-8">
<title>Hello World</title>
</head>
<body>
	<h2>Hello World</h2>
</body>
</html>
```

# SpringAppricationを実行してlocalhost:8080でHelloWorldの確認
- `DemoApprication.java`を右クリックして「実行」→「9 Spring Boot アプリケーション」をクリック
- ブラウザで`http://localhost:8080`にアクセスしてHello Worldが確認できればok!