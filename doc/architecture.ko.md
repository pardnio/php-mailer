# php-mailer - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[호출자] --> B[Mailer::send]
    A --> BK[Mailer::sendBulk]
    BK -->|메일마다 + 무작위 대기| B
    ENV[MAIL_SERVICE_* 환경 변수] --> C[생성자의 SMTP 설정]
    B --> C
    C --> D[_send의 메일 구성]
    D --> E[PHPMailer]
    E --> F[SMTP 서버]
```

## 모듈: Mailer

`pardnchiu\Mailer` 클래스는 정적 메서드 두 개를 제공하고, 보낼 때마다 새 PHPMailer 인스턴스를 만듭니다.

```mermaid
graph TB
    subgraph Mailer
        CT[__construct] --> SMTP[isSMTP / SMTPAuth / Timeout 30]
        CT --> PORT{포트 == 465?}
        PORT -->|예| SSL[SMTPS]
        PORT -->|아니요| TLS[STARTTLS]
        S[send] --> CT
        S --> PS[_send]
        PS --> FROM[setFrom]
        PS --> TO[addAddress]
        PS --> CC[addCC / addBCC]
        PS --> PR[Priority 1 / 3 / 5]
        PS --> BODY[isHTML / Body / AltBody]
        PS --> SEND[PHPMailer::send]
        SEND --> CLR[finally에서 수신자 비움]
        BULK[sendBulk] --> S
    end
    PM[phpmailer/phpmailer] --> CT
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant Caller
    participant Mailer
    participant PHPMailer
    participant SMTP
    Caller->>Mailer: sendBulk(recipients, subject, body, options)
    loop 수신자마다
        Mailer->>Mailer: send(config)
        Mailer->>PHPMailer: 환경 변수로 생성 및 설정
        Mailer->>PHPMailer: 수신자 / 참조 / 본문 / 우선순위
        PHPMailer->>SMTP: 연결 후 발송
        alt 성공
            SMTP-->>PHPMailer: 250 OK
            PHPMailer-->>Mailer: true
        else 실패
            PHPMailer-->>Mailer: 예외
            Mailer-->>Caller: 발송 실패 예외
        end
        Mailer->>Mailer: sleep(1~3 s)
    end
    Mailer-->>Caller: 결과 배열
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
