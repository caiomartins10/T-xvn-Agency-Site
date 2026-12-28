# Téxvn Agency · Viagem no Tempo (3D)

Site estático da Téxvn Agency, publicado na Vercel. Sem build: os arquivos são servidos como estão.

- `index.html`: a página inteira. O cenário (Grécia, cidade, universo) é gerado na placa de vídeo, sem baixar textura nem modelo.
- `modelo/tex.json`: o Tex em 3D. `audio/`: trilhas, baixadas só quando a pessoa liga o som.
- `capa.jpg`, `capa-m.jpg`: imagem que aparece enquanto o 3D monta (e no compartilhamento do link).
- `fotos/`, `video/`: time e vinheta.
- `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, `sobre-a-texvn.html`: camada para buscadores e IAs.
- `vercel.json`: URLs limpas, cache e cabeçalhos de segurança.

A versão em vídeo está no histórico do Git (commit 7e5d4d9).
