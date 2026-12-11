# Lucca — Demo

Hub de assistente inteligente (demonstração de conceito, dados fictícios).
HTML, CSS e JavaScript puros, sem build — é só servir os arquivos.

## Rodar local

```bash
python3 -m http.server 8000
```

Depois abre http://localhost:8000 no navegador.

## Publicar na Vercel

1. Sobe este repositório pro GitHub.
2. Em vercel.com, entra com a conta do GitHub.
3. **Add New → Project**, escolhe este repositório e clica em **Deploy**
   (não precisa mudar nenhuma configuração: é site estático).
4. A Vercel gera a URL pública. Todo `git push` na branch `main`
   publica a versão nova automaticamente.

## Estrutura

- `index.html` — página principal
- `styles.css` — estilos
- `app.js` — lógica da interface
- `manifest.webmanifest` + `sw.js` — PWA (instalável, funciona offline)
- `assets/` — imagens e ícones
