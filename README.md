<h1 align="center"> App para a conferencia de envio de Marketplace</h1>
<p align="center"><b>Conferência de envios e devoluções com leitura de QR code e código de barras</b></p>

<p align="center">
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
</p>

>  O código-fonte deste projeto é **privado**. Este repositório é uma vitrine com a visão geral, a arquitetura e a stack. Quer saber mais? Fale comigo pelo [LinkedIn](https://www.linkedin.com/in/luiz-guilherme-dos-santos-820a792a4/).

##  O que é

Um app web responsivo, **em produção**, usado na expedição para conferir pedidos da Shopee antes do envio e registrar devoluções, com fotos guardadas como evidência.

##  Destaques

-  **Leitura de QR code e código de barras** pela câmera do celular (ZXing) ou por leitor USB
-  **Integração com a API de vendedor da Shopee**: renovação de tokens, paginação, pacotes e rastreio
-  **Expansão de kits** e soma de unidades por pedido
-  **Fotos privadas com hash SHA-256**, vinculadas ao conteúdo do pacote; se o pedido muda, a conferência é refeita
-  **Fluxo de devoluções**: aguardando chegada → recebida → em conferência → encerrada
-  **Login por perfil** (admin/operador), proteção CSRF, limite de tentativas e auditoria
-  **Backup completo** com verificação de integridade e restauração testada

##  Validação em produção

- Carga inicial de **338 pedidos** conferida contra a API da Shopee, sem divergências
- **103 testes** automatizados

##  Stack

PHP 8 · MySQL · SQLite · JavaScript · ZXing · Hostinger (cron)
