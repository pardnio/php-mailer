# php-mailer - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- PHP 8.0 以上
- Composer
- PHPMailer 7.4 以上（以下の方法でインストール）
- 利用できる SMTP アカウント（Gmail ではアプリパスワードが必要）
- `$_ENV` で参照できる環境変数（`variables_order` に `E` を含めるか、`vlucas/phpdotenv` などのローダーを使用）

## インストール

### Composer を使う

```bash
composer require pardnchiu/mailer "phpmailer/phpmailer:7.5.0 as 6.12.0"
```

このパッケージは PHPMailer 6.9 を要求しますが、Composer はセキュリティ勧告を理由にそのバージョンのインストールを拒否します。2 つ目の引数で、代わりに PHPMailer 7.5.0 をインストールします。Composer はパッケージが abandoned であるとも表示しますが、インストールは完了します。

### ソースから

```bash
git clone https://github.com/pardnio/php-mailer.git
cd php-mailer
composer require "phpmailer/phpmailer:7.5.0 as 6.12.0"
```

パッケージは PSR-4 で `pardnchiu\` を `src/` に対応させています。

## 設定

### 環境変数

| 変数 | 必須 | 既定値 | 説明 |
|----------|----------|---------|-------------|
| `MAIL_SERVICE` | はい | `""` | SMTP ホスト。例: `smtp.gmail.com` |
| `MAIL_SERVICE_USER` | はい | `""` | SMTP ユーザー名。既定の差出人アドレスにもなります |
| `MAIL_SERVICE_PASSWORD` | はい | `""` | SMTP パスワードまたはアプリパスワード |
| `MAIL_SERVICE_PORT` | いいえ | `465` | `465` では SMTPS、それ以外のポートでは STARTTLS を使います |
| `MAIL_SERVICE_CHARSET` | いいえ | `UTF-8` | メールの文字コード |

```env
MAIL_SERVICE=smtp.gmail.com
MAIL_SERVICE_USER=your@gmail.com
MAIL_SERVICE_PASSWORD=your_app_password
MAIL_SERVICE_PORT=587
MAIL_SERVICE_CHARSET=UTF-8
```

固定の動作: `SMTPAuth = true`、接続タイムアウト 30 秒。

## 使い方

### 基本

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\Mailer;

try {
    Mailer::send([
        "email"   => "recipient@example.com",
        "subject" => "Test Email",
        "body"    => "<h1>Hello</h1>",
        "isHtml"  => true,
    ]);
    echo "Sent";
} catch (\Exception $e) {
    error_log($e->getMessage());
}
```

### 複数の宛先、CC、優先度

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\Mailer;

try {
    Mailer::send([
        "email" => [
            "user1@example.com" => "User One",
            "user2@example.com",
        ],
        "cc"        => ["cc@example.com" => "CC User"],
        "bcc"       => "audit@example.com",
        "subject"   => "Release Notice",
        "body"      => "<p>v1.0.0 is out.</p>",
        "altBody"   => "v1.0.0 is out.",
        "fromEmail" => "noreply@example.com",
        "fromName"  => "Release Bot",
        "priority"  => "high",
        "isHtml"    => true,
    ]);
} catch (\Exception $e) {
    error_log($e->getMessage());
}
```

### 応用: 一斉送信

`sendBulk()` は宛先ごとに `send()` を 1 回呼び出します。最初の失敗で例外をスローして残りの送信を止め、それまでの結果も返しません。失敗後も続けるには、自分のループの中で `try` と `catch` を使って `send()` を呼び出します。

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\Mailer;

$recipients = [
    "user1@example.com" => "User One",
    "user2@example.com" => "User Two",
    "user3@example.com" => "User Three",
];

try {
    $results = Mailer::sendBulk(
        $recipients,
        "Monthly Report",
        "<h1>October Report</h1>",
        ["isHtml" => true, "fromName" => "Reports"]
    );
    echo count($results) . " / " . count($recipients) . " sent";
} catch (\Exception $e) {
    error_log($e->getMessage());
}
```

## API リファレンス

### Mailer::send

```php
Mailer::send($config)
```

新しいインスタンスを作って 1 通送信し、成功すると `true` を返します。失敗すると `\Exception("郵件發送失敗: <PHPMailer ErrorInfo> - <original message>")` をスローします。サーバーが一部のアドレスを拒否した場合も、メールはほかの宛先に届き、呼び出しは例外をスローします。

| キー | 型 | 必須 | 既定値 | 説明 |
|-----|------|----------|---------|-------------|
| `email` | `string \| array` | はい | - | 宛先。配列では `"addr"` と `"addr" => "name"` を混在できます |
| `subject` | `string` | はい | - | 件名 |
| `body` | `string` | はい | - | 本文 |
| `altBody` | `string` | いいえ | - | プレーンテキストの代替本文。設定すると `body` は HTML として送信されます |
| `fromEmail` | `string` | いいえ | `MAIL_SERVICE_USER` | 差出人アドレス |
| `fromName` | `string` | いいえ | - | 差出人名 |
| `cc` | `string \| array` | いいえ | `[]` | CC。形式は `email` と同じです |
| `bcc` | `string \| array` | いいえ | `[]` | BCC。形式は `email` と同じです |
| `priority` | `string` | いいえ | - | `high`（1）／`normal`（3）／`low`（5）。大文字と小文字は区別しません |
| `isHtml` | `bool` | いいえ | `false` | 本文が HTML かどうか |

### Mailer::sendBulk

```php
Mailer::sendBulk($recipients, $subject, $body, $options = [])
```

宛先ごとに 1 通送信します。`$options` には `send()` の残りのキーを指定でき、メールの間に `sleep(rand(1, 3))` を実行します。`$recipients` のキーをキーとし、`send()` の結果を値とする配列を返します。

| `$recipients` の形式 | 宛先 | 結果のキー |
|----------------------|-----------|------------|
| `["a@x.com" => "Name"]` | `a@x.com`（名前 `Name`） | `a@x.com` |
| `["a@x.com"]` | `a@x.com` | `0` |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
