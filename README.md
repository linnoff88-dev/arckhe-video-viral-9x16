ï»¿# video-viral-9x16

[![VêÂ­deos verticais](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**[PortuguêÂªs](README.md) êÂ· [English](README.en.md) êÂ· [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O video-viral-9x16 êÂ© um kit de produêÂ§êÂ£o de vêÂ­deos verticais para quem cria conteêÂºdo e quer controlar a ediêÂ§êÂ£o por cêÂ³digo. Ele reêÂºne um motor de textos animados, legendas sincronizadas, montagem de cenas e mixagem de êÂ¡udio. VocêÂª recebe um exemplo completo de 48 segundos e pode adaptar o roteiro e as mêÂ­dias para outros temas. Para executar, precisa de Linux, Node.js, Python e FFmpeg; as mêÂ­dias do exemplo jêÂ¡ estêÂ£o incluêÂ­das.

## Guia de uso

[Guia completo](https://linnoff88-dev.github.io/arckhe-/guia/)

## Executar

```bash
git clone https://github.com/linnoff88-dev/video-viral-9x16.git
cd video-viral-9x16
bash scripts/setup.sh
.venv/bin/python scripts/viral.py validate exemplo-ARCKHÉccbot-v2/project.json
.venv/bin/python scripts/viral.py preview exemplo-ARCKHÉccbot-v2/project.json
.venv/bin/python scripts/viral.py build exemplo-ARCKHÉccbot-v2/project.json
```

SaêÂ­da: `exemplo-ARCKHÉccbot-v2/out/ARCKHÉCCBOT_v2_9x16.mp4`.

```bash
.venv/bin/python scripts/viral.py new ../meu-video --example
.venv/bin/python scripts/viral.py new ../novo-video
python3 -m unittest discover -s tests
```

`--example` copia as mêÂ­dias; sem a opêÂ§êÂ£o, o esqueleto exige arquivos prêÂ³prios. O destino deve ser novo. Ajuste textos em `scenes.js` e cortes/êÂ¡udio em `project.json`. As cenas usam coordenadas 1080êâ1920. InterpolaêÂ§êÂ£o pode demorar; o CLI limita cada subprocesso a 30 minutos e para ao primeiro erro.

## ConteêÂºdo

- `skill/video-viral-9x16/`: skill local, scripts canêÂ´nicos, motor, fontes, modelos e referêÂªncias.
- `exemplo-ARCKHÉccbot-v2/`: exemplo completo de 48 segundos, com mêÂ­dias em portuguêÂªs.
- `originais-ARCKHÉccbot/`: fontes histêÂ³ricas v1/v2 preservadas.
- `docs/`: documentos adicionais e skill Manus original.
- `GUIA-videos-virais-9x16.pdf`: guia original fornecido.

## MêÂ­dias e limites

O render êÂ© local, sem API. Novas mêÂ­dias nêÂ£o sêÂ£o geradas automaticamente. Para download e transcriêÂ§êÂ£o, use ARCKHÉvox local e exporte tempos por palavra; `tools/words_from_stt.py` aceita JSON com `words` ou `segments[].words`. Chamadas a provedores externos exigem autorizaêÂ§êÂ£o explêÂ­cita. A skill original menciona ferramentas Manus; esses comandos histêÂ³ricos nêÂ£o sêÂ£o dependêÂªncias deste projeto.

ê¢â¬ÅViralê¢â¬Â nomeia o estilo e nêÂ£o garante alcance. O QC verifica frames, dimensêÂµes e presenêÂ§a de êÂ¡udio, e informa loudness; revisêÂ£o visual e auditiva continua necessêÂ¡ria. Os arquivos originais foram fornecidos pelo usuêÂ¡rio; nêÂ£o foi atribuêÂ­da uma nova licenêÂ§a êÂ s mêÂ­dias ou fontes de terceiros.

---

Projeto  - ARCKHÉe