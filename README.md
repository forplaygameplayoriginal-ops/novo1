# FORPLAY XPRESS Site

Site estático em React/Vite com loja, cadastro obrigatório, carrinho, envio de pedido por e-mail, Pix para doação, galeria e painel admin.

## Rodar local
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Publicar
Suba todos os arquivos para o GitHub e conecte no Vercel/Netlify. Build command: `npm run build`. Output: `dist`.

## Admin
Senha inicial: `forplay2026`.
Altere a constante `ADMIN_PASS` em `src/main.jsx` antes de publicar oficialmente.

## Limitação importante
Esta versão não usa banco de dados. Admin, produtos e galeria salvam no navegador via localStorage. Para salvar para todos os visitantes, precisa backend/banco de dados.
