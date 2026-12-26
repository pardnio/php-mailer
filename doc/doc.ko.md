# php-mailer - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- PHP 8.0 이상
- Composer
- PHPMailer 7.4 이상(아래 방법으로 설치)
- 사용할 수 있는 SMTP 계정(Gmail은 앱 비밀번호 필요)
- `$_ENV` 변수에서 읽을 수 있는 환경 변수(`variables_order` 설정에 `E` 포함, 또는 `vlucas/phpdotenv` 같은 로더 사용)

## 설치

### Composer 사용

```bash
composer require pardnchiu/mailer "phpmailer/phpmailer:7.5.0 as 6.12.0"
```

이 패키지는 PHPMailer 6.9를 요구하지만 Composer는 보안 권고 때문에 해당 버전의 설치를 거부합니다. 두 번째 인수가 대신 PHPMailer 7.5.0을 설치합니다. Composer는 패키지가 abandoned 상태라고도 표시하지만 설치는 완료됩니다.

### 소스에서 설치

```bash
git clone https://github.com/pardnio/php-mailer.git
cd php-mailer
composer require "phpmailer/phpmailer:7.5.0 as 6.12.0"
```

패키지는 PSR-4로 `pardnchiu\` 네임스페이스를 `src/` 디렉터리에 연결합니다.

## 설정

### 환경 변수

| 변수 | 필수 | 기본값 | 설명 |
|----------|----------|---------|-------------|
| `MAIL_SERVICE` | 예 | `""` | SMTP 호스트. 예: `smtp.gmail.com` |
| `MAIL_SERVICE_USER` | 예 | `""` | SMTP 사용자 이름. 기본 발신자 주소로도 쓰입니다 |
| `MAIL_SERVICE_PASSWORD` | 예 | `""` | SMTP 비밀번호 또는 앱 비밀번호 |
| `MAIL_SERVICE_PORT` | 아니요 | `465` | `465` 포트는 SMTPS, 그 밖의 포트는 STARTTLS를 사용합니다 |
| `MAIL_SERVICE_CHARSET` | 아니요 | `UTF-8` | 메일의 문자 집합 |

```env
MAIL_SERVICE=smtp.gmail.com
MAIL_SERVICE_USER=your@gmail.com
MAIL_SERVICE_PASSWORD=your_app_password
MAIL_SERVICE_PORT=587
MAIL_SERVICE_CHARSET=UTF-8
```

고정 동작: `SMTPAuth = true`, 연결 제한 시간 30초.

## 사용법

### 기본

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

### 여러 수신자, 참조, 우선순위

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

### 고급: 대량 발송

`sendBulk()` 메서드는 수신자마다 `send()` 메서드를 한 번 호출합니다. 첫 실패에서 예외를 던지고 나머지 발송을 멈추며, 그때까지의 결과도 반환하지 않습니다. 실패 후 계속하려면 직접 작성한 반복문에서 `try` 및 `catch` 블록으로 `send()` 메서드를 호출하세요.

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

## API 레퍼런스

### Mailer::send

```php
Mailer::send($config)
```

새 인스턴스를 만들어 메일 한 통을 보내고 성공하면 `true` 값을 반환합니다. 실패하면 `\Exception("郵件發送失敗: <PHPMailer ErrorInfo> - <original message>")` 예외를 던집니다. 서버가 일부 주소를 거부해도 메일은 다른 수신자에게 발송되고 호출은 예외를 던집니다.

| 키 | 타입 | 필수 | 기본값 | 설명 |
|-----|------|----------|---------|-------------|
| `email` | `string \| array` | 예 | - | 수신자. 배열에서는 `"addr"` 형식과 `"addr" => "name"` 형식을 섞을 수 있습니다 |
| `subject` | `string` | 예 | - | 제목 |
| `body` | `string` | 예 | - | 본문 |
| `altBody` | `string` | 아니요 | - | 일반 텍스트 대체 본문. 설정하면 `body` 필드는 HTML로 발송됩니다 |
| `fromEmail` | `string` | 아니요 | `MAIL_SERVICE_USER` | 발신자 주소 |
| `fromName` | `string` | 아니요 | - | 발신자 이름 |
| `cc` | `string \| array` | 아니요 | `[]` | 참조. 형식은 `email` 필드와 같습니다 |
| `bcc` | `string \| array` | 아니요 | `[]` | 숨은 참조. 형식은 `email` 필드와 같습니다 |
| `priority` | `string` | 아니요 | - | `high`(1) / `normal`(3) / `low`(5), 대소문자 구분 없음 |
| `isHtml` | `bool` | 아니요 | `false` | 본문이 HTML인지 여부 |

### Mailer::sendBulk

```php
Mailer::sendBulk($recipients, $subject, $body, $options = [])
```

수신자마다 한 통씩 보냅니다. `$options` 인수에는 `send()` 메서드의 나머지 키를 쓸 수 있고, 메일 사이에 `sleep(rand(1, 3))` 코드를 실행합니다. `$recipients` 배열의 키를 키로, `send()` 메서드의 결과를 값으로 하는 배열을 반환합니다.

| `$recipients` 형식 | 수신자 | 결과 키 |
|----------------------|-----------|------------|
| `["a@x.com" => "Name"]` | `a@x.com`(이름 `Name`) | `a@x.com` |
| `["a@x.com"]` | `a@x.com` | `0` |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
