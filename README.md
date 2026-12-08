# Téxvn Agency · Viagem no Tempo

Site estático da Téxvn Agency (texvnagency.com.br), publicado na Vercel.

- `index.html` — a página inteira (Viagem no Tempo: Grécia → cidade → universo, com o Tex em 3D).
- `fundo/d/<cena>.mp4` — vídeos do fundo no computador (1920×1080, H.264).
- `fundo/m/<cena>.mp4` — vídeos do fundo no celular (810×1440, vertical, recorte nativo).
- `fundo/p/` — primeiro quadro de cada vídeo (pôster).

A viagem anda por etapas: "Próxima" (ou rodinha, setas, deslize) toca o vídeo até a parada seguinte; "Voltar" pula para a anterior.
- `audio/`, `fotos/`, `modelo/tex.json`, `video/` — trilha, fotos do time, Tex 3D e vídeo da vitrine.
- `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, `sobre-a-texvn.html` — camada para buscadores e IAs.
- `vercel.json` — URLs limpas (/arche, /kinesis, /time, /diagnostico) e cache longo para as mídias.

Não há build: a Vercel serve os arquivos como estão. Todo push no `main` publica.
