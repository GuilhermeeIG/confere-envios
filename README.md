<h1 align="center">Confere</h1>
<p align="center">Shipment and returns verification web app with QR code and barcode scanning</p>

<p align="center">
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
</p>


> **Note:** the source code is private (company project). This repository is a technical overview: what it does and how it is built. Happy to walk through the code in an interview — reach me on [LinkedIn](https://www.linkedin.com/in/guilherme-vytacore/).

## Overview

A responsive web app for the packing floor: verify Shopee orders before shipping and log returns, with photos stored as evidence. Published on Hostinger (PHP 8.3 + MySQL, sync cron every 5 minutes and backups).

## Highlights

- **QR code and barcode scanning** with the phone camera (ZXing, decoded in the browser — labels never go to a third-party service) or a USB scanner
- **Shopee Open Platform v2 client**: shop OAuth, HMAC-SHA256 request signing, token refresh and paginated sync of orders, packages and tracking numbers
- **Resumable sync**: 14-day window, overlapping cursor, batches of 10 and a retry queue for orders without a label yet
- **Domain rules**: bundle expansion by SKU, orders split into several packages, and the package total must match the order composition (transactional import)
- **Private evidence photos**: re-encoded JPEG without metadata (no GPS), SHA-256 hash bound to the package contents — if the order changes, it must be verified again
- **Returns workflow**: awaiting arrival, received, under inspection, closed
- **Security**: role-based login (admin / operator), CSRF protection, login throttling and audit log
- **Backups** with integrity checks and a restore that refuses a non-empty database

## Flow

```mermaid
flowchart LR
  SCAN["Scan label<br/>camera or USB"] --> FIND["Match order<br/>order, tracking or package"]
  FIND --> ITEMS["Expand bundles<br/>count units"]
  ITEMS --> PHOTO["Capture photo<br/>SHA-256"]
  PHOTO --> OK["Verified"]
  API["Shopee Open Platform v2"] --> FIND
```

## Testing

About 100 automated checks in project scripts: domain rules, the Shopee client against mocked responses, OAuth, HTTP/CSRF, and end-to-end tests with Playwright on a 390 px screen with a simulated camera (they only run against localhost in demo mode, never against production).

## Tech stack

PHP 8 (PDO), MySQL, SQLite (tests), JavaScript, ZXing, Playwright, Hostinger (cron)

---

<details>
<summary><b>Versão em português</b></summary>

> **Observação:** o código-fonte é privado (projeto da empresa). Este repositório é uma visão técnica do projeto. Posso apresentar o código em uma entrevista — fale comigo pelo [LinkedIn](https://www.linkedin.com/in/guilherme-vytacore/).

## Visão geral

App web responsivo para a expedição: conferir pedidos da Shopee antes do envio e registrar devoluções, com fotos guardadas como evidência. Publicado na Hostinger (PHP 8.3 + MySQL, cron de sincronização a cada 5 minutos e backup).

## Destaques

- **Leitura de QR code e código de barras** pela câmera (ZXing, no próprio navegador) ou leitor USB
- **Cliente da Shopee Open Platform v2**: OAuth da loja, assinatura HMAC-SHA256, renovação de token e sincronização paginada de pedidos, pacotes e rastreios
- **Sincronização retomável**: janela de 14 dias, cursor com sobreposição, lotes de 10 e fila de nova tentativa
- **Regras de domínio**: expansão de kits por SKU, pedido dividido em vários pacotes e soma dos pacotes conferida contra a composição do pedido
- **Fotos privadas** sem metadados (sem GPS) e com hash SHA-256 ligado ao conteúdo do pacote
- **Fluxo de devoluções** completo
- **Login por perfil**, CSRF, limite de tentativas e auditoria
- **Backup** com verificação de integridade e restauração que recusa banco com dados
- **Cerca de 100 verificações automatizadas**, incluindo ponta a ponta com Playwright

## Stack

PHP 8 (PDO), MySQL, SQLite (testes), JavaScript, ZXing, Playwright, Hostinger (cron)

</details>
