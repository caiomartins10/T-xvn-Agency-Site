# Téxvn Agency · Viagem no Tempo

Site estático da Téxvn Agency (texvnagency.com.br), publicado na Vercel.

- `index.html` — a página inteira (Viagem no Tempo: Grécia → cidade → universo, com o Tex em 3D).
- `fundo/d/<cena>/01..64.webp` — quadros do fundo no computador (1920×1080).
- `fundo/m/<cena>/01..48.webp` — quadros do fundo no celular (864×1440, vertical).
- `audio/`, `fotos/`, `modelo/tex.json`, `video/` — trilha, fotos do time, Tex 3D e vídeo da vitrine.
- `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, `sobre-a-texvn.html` — camada para buscadores e IAs.
- `vercel.json` — URLs limpas (/arche, /kinesis, /time, /diagnostico) e cache longo para as mídias.

Não há build: a Vercel serve os arquivos como estão. Todo push no `main` publica.
