# URL Shortener — Front-end 🔗

Interface em React + TypeScript do encurtador de URL. Ela consome a API em Go do repositório parceiro: [url-shortener-go](https://github.com/christoffer1009/url-shortener-go).

## Como funciona

Você cola uma URL longa, o front envia para `POST http://localhost:8080/api/shorten` e exibe a URL curta gerada pela API (Go + Gin + Redis).

## Stack

- **React 18 + TypeScript**
- **Vite** para dev/build e **Tailwind CSS** para estilos

## Como rodar

Primeiro suba a API seguindo o README do [url-shortener-go](https://github.com/christoffer1009/url-shortener-go) (ela precisa estar em `localhost:8080`). Depois:

```bash
git clone https://github.com/christoffer1009/url-shortener-react.git
cd url-shortener-react
npm install
npm run dev
```

## Status

Projeto de 2023, mantido como registro de portfólio. Um remake do par (API + front) está planejado.
