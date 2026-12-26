最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** php-mailer の保守は終了しています。最終リリースは `v1.0.0` です。パッケージは Packagist に残りますが、新機能、不具合の修正、セキュリティ更新は公開せず、issue と pull request も受け付けません。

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://php-mailer.pardn.io/ja/">ドキュメント</a>
</p>

***

> 環境変数による SMTP 設定、ポートに応じた暗号化、送信制限に配慮した一斉送信を備えた PHP メールライブラリ

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `composer require pardnchiu/mailer "phpmailer/phpmailer:7.5.0 as 6.12.0"` · [ドキュメント](./doc.ja.md)

- **環境変数で設定** — SMTP のホスト、認証情報、ポート、文字コードをすべて環境変数から読み取るため、静的メソッドを 1 回呼び出すだけで送信できます。
- **ポートに応じた暗号化** — ポート 465 では自動的に SMTPS、それ以外では STARTTLS を使い、暗号化方式を選ぶ必要がありません。
- **柔軟な宛先の形式** — To、CC、BCC のそれぞれに、文字列、アドレスのリスト、アドレスと名前の対応を指定できます。
- **送信制限に配慮した一斉送信** — Gmail や iCloud などの制限に触れないよう、メールの間に 1～3 秒のランダムな待ち時間を入れます。
- **優先度と 2 形式の本文** — 高、通常、低の優先度に対応し、HTML 本文にプレーンテキスト版を添えられます。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    A[呼び出し元] --> B[Mailer::send / sendBulk]
    ENV[MAIL_SERVICE_* 環境変数] --> C[SMTP 設定]
    B --> C
    C --> D[宛先 / CC / 優先度]
    D --> E[PHPMailer]
    E --> F[SMTP サーバー]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/php-mailer/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-mailer/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-mailer&cache_bust=2026-12-26" alt="php-mailer contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
