# Amazon 商品検索ツール（バーコード）

バーコードの番号でAmazon.co.jpを検索し、商品名、メーカー、価格の目安を表示するC#のコンソールアプリです。Seleniumでブラウザーを操作します。

## 構成

- `ScanBarcodeConsoleApp/Program.cs`: 処理の本体

## 環境

- .NET Framework 4.5.2
- Selenium WebDriver（Microsoft Edge）

## 使い方

```bat
ScanBarcodeConsoleApp.exe <バーコード番号>
```

番号を省略すると、コードに書かれたサンプルの番号で検索します。

## 注意

- 2017年当時のページ構成に合わせているため、現在は動作しない可能性があります。
- 利用する前に、対象サイトの利用規約を確認してください。
