# php-mailer - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    A[呼び出し元] --> B[Mailer::send]
    A --> BK[Mailer::sendBulk]
    BK -->|1 通ごと + ランダムな待機| B
    ENV[MAIL_SERVICE_* 環境変数] --> C[コンストラクターの SMTP 設定]
    B --> C
    C --> D[_send によるメールの組み立て]
    D --> E[PHPMailer]
    E --> F[SMTP サーバー]
```

## モジュール: Mailer

`pardnchiu\Mailer` は 2 つの静的メソッドを公開し、送信のたびに新しい PHPMailer インスタンスを作ります。

```mermaid
graph TB
    subgraph Mailer
        CT[__construct] --> SMTP[isSMTP / SMTPAuth / Timeout 30]
        CT --> PORT{ポート == 465?}
        PORT -->|はい| SSL[SMTPS]
        PORT -->|いいえ| TLS[STARTTLS]
        S[send] --> CT
        S --> PS[_send]
        PS --> FROM[setFrom]
        PS --> TO[addAddress]
        PS --> CC[addCC / addBCC]
        PS --> PR[Priority 1 / 3 / 5]
        PS --> BODY[isHTML / Body / AltBody]
        PS --> SEND[PHPMailer::send]
        SEND --> CLR[finally で宛先を消去]
        BULK[sendBulk] --> S
    end
    PM[phpmailer/phpmailer] --> CT
```

## データの流れ

```mermaid
sequenceDiagram
    participant Caller
    participant Mailer
    participant PHPMailer
    participant SMTP
    Caller->>Mailer: sendBulk(recipients, subject, body, options)
    loop 宛先ごと
        Mailer->>Mailer: send(config)
        Mailer->>PHPMailer: 環境変数から作成と設定
        Mailer->>PHPMailer: 宛先 / CC / 本文 / 優先度
        PHPMailer->>SMTP: 接続して送信
        alt 成功
            SMTP-->>PHPMailer: 250 OK
            PHPMailer-->>Mailer: true
        else 失敗
            PHPMailer-->>Mailer: 例外
            Mailer-->>Caller: 送信失敗をスロー
        end
        Mailer->>Mailer: sleep(1~3 s)
    end
    Mailer-->>Caller: 結果の配列
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
