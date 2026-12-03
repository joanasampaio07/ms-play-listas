# M&S Play — Listas (Canais e On Demand)

Repositório estático para hospedar as listas do **M&S Play** via **Cloudflare Pages** (`*.pages.dev`) ou **GitHub Pages**.

## Arquivos

- `canais/catalogo.txt` — Lista de canais ao vivo
- `filmes/catalogo.txt` — Lista de filmes, séries, animes, doramas, novelas e kids

## Formato de cada item

```txt
canal: Nome do Canal ou Filme
categoria: Filmes
logo: https://link-da-capa.jpg
qualidade: FHD
fonte: https://seu-stream.m3u8
```

## Como conectar ao Cloudflare Pages (`*.pages.dev`)

1. Acesse [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Selecione este repositório (`ms-play-listas`).
3. Deixe **Build command** vazio e **Build output directory** como `/`.
4. Clique em **Save and Deploy**.
5. Use os links gerados no M&S Play:
   - Canais: `https://<seu-projeto>.pages.dev/canais/catalogo.txt`
   - Filmes: `https://<seu-projeto>.pages.dev/filmes/catalogo.txt`
