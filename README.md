# 🐕 Caramela — Campanha de Doação Pix

[![Security headers grade](https://astrae.us/api/v1/tools/badge/headers/caramela-dog.netlify.app.svg)](https://astrae.us/tools/headers)

Site estático de arrecadação para cuidados veterinários da **Caramela**, uma
cadela resgatada e recém-adotada. QR Code Pix, Copia e Cola com valores
pré-preenchidos, métricas anônimas e **zero rastreamento** de usuários.

> **URL oficial:** https://caramela-dog.netlify.app
> **Chave Pix:** `37c7df39-63cf-4244-83e0-61554bf93135`
> **Telegram:** [t.me/CaramelaDog](https://t.me/CaramelaDog)

---

## ⚠️ Combate à fraude

O conteúdo deste site pode ser copiado; o **domínio não**. Antes de doar:

1. Confira o endereço na barra do navegador: `caramela-dog.netlify.app`
2. Confira a chave Pix exibida no app do banco antes de confirmar
3. Nunca informe senha, código de confirmação ou dados de cartão

Qualquer outra URL que peça doação em nome da Caramela é falsificação.
Relatos de fraude: [t.me/CaramelaDog](https://t.me/CaramelaDog).

---

## 🧱 Stack

| Camada | Tecnologia | Por quê |
|--------|-----------|---------|
| Hospedagem | Netlify | Suporte nativo a `_headers` (GitHub Pages não tem) |
| Markup | HTML5 + Tailwind (CDN) | Zero build, iteração rápida |
| Tipografia | Silkscreen + IBM Plex Mono | Estética retrô pixel-art coerente |
| Ícones | Pixelarticons (SVG inline) | Renderização consistente, sem webfont |
| Métricas | Google Apps Script + Sheets | Analytics anônimo, sem cookies |
| Pagamento | Pix BR Code (EMV) | QR + Copia e Cola com CRC16 válido |

## 🏗️ Arquitetura

```mermaid
graph TD
    A[index.html] --> B[QR Code estático]
    A --> C[Copia e Cola]
    A --> D[trackClick]
    C -->|payload BR Code| E[Área de transferência]
    D -->|POST| F[Apps Script]
    F --> G[Google Sheets]

    H[termos.html] --> I[Documento legal + anti-fraude]
    J[_headers] --> K[CSP + headers de segurança]
    L[manifesto.txt] --> M[Registro de autenticidade]

    style A fill:#f9d5c4,stroke:#5E3023
    style F fill:#d4edda,stroke:#28a745
    style G fill:#d4edda,stroke:#28a745
```

O fluxo de doação é **100% client-side**: o payload Pix é gerado no navegador
e copiado para a área de transferência. Nenhum servidor intermediário toca
em valores bancários.

## 🔒 Segurança implementada

Decisões documentadas — relevantes para auditoria e conformidade LGPD.

### Identidade
- **2FA** no GitHub via app autenticador (não SMS)
- **Gerenciador de senhas** (Proton Pass) com senha única e longa
- **Recovery codes** gerados e armazenados offline

### Headers de segurança (`_headers`)
| Header | Valor | Mitiga |
|--------|-------|--------|
| `Content-Security-Policy` | `frame-ancestors 'none'; object-src 'none'; base-uri 'self'; upgrade-insecure-requests` | Clickjacking, `<object>` malicioso, `<base>` hijack |
| `X-Frame-Options` | `DENY` | Clickjacking (legacy) |
| `X-Content-Type-Options` | `nosniff` | MIME confusion attacks |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Vazamento de URL para CDNs |
| `Permissions-Policy` | nega câmera/mic/geoloc/USB/etc. | Acesso indevido a APIs sensíveis |
| `Cross-Origin-Opener-Policy` | `same-origin` | Isolamento de janela |

**Resultado:** nota **A+** no [SecurityHeaders](https://securityheaders.com).

### Privacidade
- **Zero cookies**, zero fingerprinting, zero dados pessoais coletados
- Métricas registram apenas `{botao, valor, token}` — LGPD-safe
- `connect-src` restringe fetch ao Apps Script

### Superfície de ataque
Site estático **sem backend próprio** → descarta SQLi, RCE, upload malicioso.
Vetores reais limitados a:
- Supply-chain de CDN (mitigado por CSP em `script-src`/`style-src`)
- Comprometimento da conta GitHub (mitigado por 2FA + senha forte)
- Clone de marca / phishing (mitigado por URL canônica + manifesto + aviso)
- Spam em métricas (mitigado por token compartilhado no Apps Script)

## 📊 Métricas (anônimas)

Cada clique em botão de doação envia `{botao, valor, token}` ao Apps Script,
que grava `timestamp | botão | valor` em uma planilha. O token descarta spam
automatizado. **Nenhum dado pessoal é trafegado ou armazenado.**

## 🚀 Rodando localmente

```bash
git clone https://github.com/hbellini-arch/Caramela-Dog
cd Caramela-Dog
python3 -m http.server 8000
# abra http://127.0.0.1:8000
```

## 🗂️ Estrutura

```
.
├── index.html      # página principal (doação)
├── termos.html     # termos, política e seção anti-fraude
├── _headers        # cabeçalhos de segurança (Netlify)
├── manifesto.txt   # registro público de autenticidade
└── images/         # QR, fotos e pixel-art
```

## 🧠 Decisões de segurança (e por que não outras)

- **CSP mínima, não restritiva:** uma CSP com whitelist completa de CDNs é
  frágil em editor web e quebra silenciosamente métricas/imagens. A CSP
  atual entrega os controles de maior impacto sem risco operacional.
- **`'unsafe-inline'` aceito:** necessário por handlers e `<style>` inline.
  O site não tem input de usuário, então XSS inline não é vetor real.
- **GitHub Pages desativado:** manter duas URLs públicas com o mesmo
  conteúdo enfraquece o anti-phishing e cria superfície sem headers.
- **Netlify sobre GitHub Pages:** o `_headers` só funciona nativamente no
  Netlify. No GitHub Pages a nota era D; no Netlify, A+.

## ⚠️ Limitações honestas

- O subdomínio `netlify.app` é compartilhado — um golpista pode registrar
  `caramela-dog-2.netlify.app`. Mitigação real exigiria domínio próprio.
- O token do Apps Script está no HTML público — protege contra spam
  automatizado, não contra ataque direcionado.
- A CSP não restringe `script-src` — vulnerável a XSS inline se um dia
  houver input de usuário (hoje não há).

## 📝 Licença / contato

Projeto pessoal sem fins lucrativos. Dúvidas ou reportes de fraude:
[t.me/CaramelaDog](https://t.me/CaramelaDog).

---

*Feito com atenção aos detalhes — para a Caramela.* 🐾
