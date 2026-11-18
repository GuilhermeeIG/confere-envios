<h1 align="center">Confere</h1>
<p align="center">Shipment and returns verification app with QR code and barcode scanning — in production</p>

<p align="center">
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
</p>


> **Note:** the source code is private (production systems). This repository is a technical overview: what it does, how it is built and what it looks like. Happy to walk through the code in an interview — reach me on [LinkedIn](https://www.linkedin.com/in/guilherme-vytacore/).

## Overview

A responsive web app used on the packing floor to verify Shopee orders before shipping and to log returns, with photos stored as evidence.

## Highlights

- **QR code and barcode scanning** with the phone camera (ZXing) or a USB scanner
- **Shopee seller API integration**: token refresh, pagination, packages and tracking
- **Bundle expansion** and per-order unit counts
- **Private photos with SHA-256 hashes**, bound to the package contents — if the order changes, verification is required again
- **Returns workflow**: awaiting arrival, received, under inspection, closed
- **Role-based login** (admin / operator), CSRF protection, login throttling and audit log
- **Full backups** with integrity checks and tested restore

## Flow

```mermaid
flowchart LR
  SCAN["Scan label<br/>camera or USB"] --> FIND["Match order<br/>order, tracking or package"]
  FIND --> ITEMS["Expand bundles<br/>count units"]
  ITEMS --> PHOTO["Capture photo<br/>SHA-256"]
  PHOTO --> OK["Verified"]
  API["Shopee seller API"] --> FIND
```

## Validated in production

- Initial load of **338 orders** checked against the Shopee API with zero discrepancies
- **103 automated tests**

## Tech stack

PHP 8, MySQL, SQLite, JavaScript, ZXing, Hostinger (cron)

---

<details>
<summary><b>Versão em português</b></summary>

> **Observação:** o código-fonte é privado (sistemas em produção). Este repositório é uma visão técnica do projeto. Posso apresentar o código em uma entrevista — fale comigo pelo [LinkedIn](https://www.linkedin.com/in/guilherme-vytacore/).

## Visão geral

App web responsivo, em produção, usado na expedição para conferir pedidos da Shopee antes do envio e registrar devoluções, com fotos guardadas como evidência.

## Destaques

- **Leitura de QR code e código de barras** pela câmera ou leitor USB
- **API de vendedor da Shopee**: renovação de tokens, paginação, pacotes e rastreio
- **Expansão de kits** e soma de unidades por pedido
- **Fotos privadas com hash SHA-256** vinculadas ao conteúdo do pacote
- **Fluxo de devoluções** completo
- **Login por perfil**, CSRF, limite de tentativas e auditoria
- **Backup completo** com verificação de integridade e restauração testada
- **338 pedidos** conferidos contra a API sem divergências e **103 testes** automatizados

## Stack

PHP 8, MySQL, SQLite, JavaScript, ZXing, Hostinger (cron)

</details>
