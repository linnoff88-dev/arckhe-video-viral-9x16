# video-viral-9x16

[![VÃ­deos verticais](guia/assets/banner.jpg)](https://inematds.github.io/video-viral-9x16/guia/)

**[PortuguÃªs](README.md) Â· [English](README.en.md) Â· [EspaÃ±ol](README.es.md)**

## O que Ã©

O video-viral-9x16 Ã© um kit de produÃ§Ã£o de vÃ­deos verticais para quem cria conteÃºdo e quer controlar a ediÃ§Ã£o por cÃ³digo. Ele reÃºne um motor de textos animados, legendas sincronizadas, montagem de cenas e mixagem de Ã¡udio. VocÃª recebe um exemplo completo de 48 segundos e pode adaptar o roteiro e as mÃ­dias para outros temas. Para executar, precisa de Linux, Node.js, Python e FFmpeg; as mÃ­dias do exemplo jÃ¡ estÃ£o incluÃ­das.

## Guia de uso

[Guia completo](https://inematds.github.io/video-viral-9x16/guia/)

## Executar

```bash
git clone https://github.com/inematds/video-viral-9x16.git
cd video-viral-9x16
bash scripts/setup.sh
.venv/bin/python scripts/viral.py validate exemplo-inemaccbot-v2/project.json
.venv/bin/python scripts/viral.py preview exemplo-inemaccbot-v2/project.json
.venv/bin/python scripts/viral.py build exemplo-inemaccbot-v2/project.json
```

SaÃ­da: `exemplo-inemaccbot-v2/out/INEMACCBOT_v2_9x16.mp4`.

```bash
.venv/bin/python scripts/viral.py new ../meu-video --example
.venv/bin/python scripts/viral.py new ../novo-video
python3 -m unittest discover -s tests
```

`--example` copia as mÃ­dias; sem a opÃ§Ã£o, o esqueleto exige arquivos prÃ³prios. O destino deve ser novo. Ajuste textos em `scenes.js` e cortes/Ã¡udio em `project.json`. As cenas usam coordenadas 1080Ã—1920. InterpolaÃ§Ã£o pode demorar; o CLI limita cada subprocesso a 30 minutos e para ao primeiro erro.

## ConteÃºdo

- `skill/video-viral-9x16/`: skill local, scripts canÃ´nicos, motor, fontes, modelos e referÃªncias.
- `exemplo-inemaccbot-v2/`: exemplo completo de 48 segundos, com mÃ­dias em portuguÃªs.
- `originais-inemaccbot/`: fontes histÃ³ricas v1/v2 preservadas.
- `docs/`: documentos adicionais e skill Manus original.
- `GUIA-videos-virais-9x16.pdf`: guia original fornecido.

## MÃ­dias e limites

O render Ã© local, sem API. Novas mÃ­dias nÃ£o sÃ£o geradas automaticamente. Para download e transcriÃ§Ã£o, use inemavox local e exporte tempos por palavra; `tools/words_from_stt.py` aceita JSON com `words` ou `segments[].words`. Chamadas a provedores externos exigem autorizaÃ§Ã£o explÃ­cita. A skill original menciona ferramentas Manus; esses comandos histÃ³ricos nÃ£o sÃ£o dependÃªncias deste projeto.

â€œViralâ€ nomeia o estilo e nÃ£o garante alcance. O QC verifica frames, dimensÃµes e presenÃ§a de Ã¡udio, e informa loudness; revisÃ£o visual e auditiva continua necessÃ¡ria. Os arquivos originais foram fornecidos pelo usuÃ¡rio; nÃ£o foi atribuÃ­da uma nova licenÃ§a Ã s mÃ­dias ou fontes de terceiros.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe