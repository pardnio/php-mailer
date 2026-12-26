최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** php-mailer는 더 이상 유지보수되지 않으며 최종 릴리스는 `v1.0.0`입니다. 패키지는 Packagist에 남아 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않으며 issue와 pull request도 더 이상 받지 않습니다.

***

<p align="center">
<strong>SEND SMTP MAIL IN ONE STATIC CALL!</strong>
</p>

<p align="center">
<a href="https://packagist.org/packages/pardnchiu/mailer"><img src="https://img.shields.io/packagist/v/pardnchiu/mailer?include_prereleases&style=for-the-badge" alt="Packagist"></a>
<a href="https://packagist.org/packages/pardnchiu/mailer"><img src="https://img.shields.io/packagist/dt/pardnchiu/mailer?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://packagist.org/packages/pardnchiu/mailer"><img src="https://img.shields.io/packagist/l/pardnchiu/mailer?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://php-mailer.pardn.io/ko/">문서</a>
</p>

***

> 환경 변수 기반 SMTP 설정, 포트별 암호화, 발송 한도를 고려한 대량 발송을 갖춘 PHP 메일 라이브러리

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `composer require pardnchiu/mailer "phpmailer/phpmailer:7.5.0 as 6.12.0"` · [전체 문서](./doc.ko.md)

- **환경 변수로 설정** — SMTP 호스트, 인증 정보, 포트, 문자 집합을 모두 환경 변수에서 읽으므로 정적 호출 한 번으로 발송합니다.
- **포트별 암호화** — 465 포트는 자동으로 SMTPS를, 그 밖의 포트는 STARTTLS를 사용하므로 암호화 방식을 고를 필요가 없습니다.
- **유연한 수신자 형식** — 수신, 참조, 숨은 참조에 각각 문자열, 주소 목록, 주소와 이름의 대응을 쓸 수 있습니다.
- **발송 한도를 고려한 대량 발송** — Gmail, iCloud 같은 서비스의 한도에 걸리지 않도록 메일 사이에 1~3초를 무작위로 기다립니다.
- **우선순위와 두 가지 본문 형식** — 높음, 보통, 낮음 우선순위를 지원하고 HTML 본문에 일반 텍스트 버전을 함께 담을 수 있습니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[호출자] --> B[Mailer::send / sendBulk]
    ENV[MAIL_SERVICE_* 환경 변수] --> C[SMTP 설정]
    B --> C
    C --> D[수신자 / 참조 / 우선순위]
    D --> E[PHPMailer]
    E --> F[SMTP 서버]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/php-mailer/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-mailer/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-mailer&cache_bust=2026-12-26" alt="php-mailer contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
