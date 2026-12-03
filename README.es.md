[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# sitemap-lastmod-audit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`sitemap-lastmod-audit` es una herramienta de línea de comandos gratuita y
de código abierto que comprueba si las fechas `<lastmod>` de un sitemap
dicen la verdad sobre las páginas y si las URL que aparecen allí deberían
estar en un sitemap. Lee el sitemap (índice, `.xml.gz` o `robots.txt`
incluidos), audita cada `<lastmod>` y, con `--verify`, descarga una muestra
de páginas y compara la fecha del sitemap con las fechas que declara cada
página.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La herramienta imprime su informe en portugués de Brasil.

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos de auditoría del lastmod del sitemap |
| Para quién es | Profesionales de SEO y desarrolladores, también en pipelines de CI/CD |
| Problema que resuelve | Los generadores que ponen la fecha del build en cada URL rompen la coherencia de lastmod en la que Google dice apoyarse |
| Qué verifica | `<lastmod>` ausente o inválido, fechas futuras, fechas repetidas, URL duplicadas, divergencia con las fechas de la página, estado distinto de 200, redirecciones, canonical a otra URL, noindex |
| Entrada | URL del sitemap, índice, `.xml.gz`, `robots.txt` o archivo local (`--file`) |
| Salida | Informe en la terminal, CSV opcional con una fila por URL, código de salida 1 con `--strict` |
| Requisitos | Python 3.9+, `requests` |
| Dónde se ejecuta | Localmente, leyendo solo el sitemap, salvo cuando `--verify` descarga una muestra de páginas con un rastreo cortés |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Búsqueda de Google (programación del rastreo y sitemaps) |
| Limitaciones | No ejecuta JavaScript y no puede saber cuándo cambió realmente el texto, solo lo que declaran el sitemap y la página |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

La documentación de Google sobre cómo crear sitemaps (Google Search Central,
página actualizada en 2026) dice que Google usa `<lastmod>` cuando es
precisa de forma "consistente y verificable", por ejemplo cuando coincide
con la última modificación de la página, y que ignora `<changefreq>` y
`<priority>`:
[Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
En junio de 2023, la publicación
[Sitemaps ping endpoint is going away](https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping)
añadió que `lastmod` se usa como señal para programar el rastreo de URL ya
descubiertas, que debe estar en un formato de fecha compatible y que debe
reflejar el último cambio significativo de la página, no un cambio en la
barra lateral o en el pie de página.

Un generador de sitemaps que estampa la fecha del build en todas las URL
rompe justamente esa consistencia. `sitemap-lastmod-audit` encuentra esos
patrones y, en una muestra, compara el sitemap con la propia página.

## Qué verifica

En el archivo del sitemap, para cada URL:

1. **`<lastmod>` ausente.**
2. **Formato no válido.** Cualquier cosa fuera de los formatos W3C Datetime
   (`2026`, `2026-09`, `2026-09-28`, o fecha y hora con zona horaria, como
   `2026-09-28T10:00:00+00:00`).
3. **Fecha en el futuro.**
4. **Muchas URL con el mismo `<lastmod>`.** Cuando el valor más común cubre
   `--same-ratio` de las URL o más (0.5 por defecto), el informe muestra la
   fecha y el porcentaje, para todo el sitemap y para cada sitemap hijo. Es
   una señal de lastmod generado en el build.
5. **Todas las URL iguales al índice de sitemaps.** Todas las URL de un
   sitemap hijo con el mismo `<lastmod>` que el índice declara para ese
   hijo.
6. **URL listada más de una vez.**

Con `--verify`, sobre una muestra aleatoria (`--sample`, 20 por defecto,
`--seed` para repetir el resultado) y con un rastreo educado:

7. **Divergencia de fechas.** Compara `<lastmod>` con el `dateModified` del
   JSON-LD del nodo principal y con la meta etiqueta
   `article:modified_time` u `og:updated_time`, y señala una diferencia
   mayor que `--tolerance-days` (2 por defecto). El encabezado
   `Last-Modified` solo cuenta cuando la página no tiene fecha propia,
   porque en páginas de CMS con caché suele reflejar la hora de la caché; en
   los demás casos se informa como dato informativo.
8. **URL que no deberían estar en el sitemap.** Estado distinto de 200,
   redirecciones, una canonical que apunta a otra URL o `noindex` (meta
   robots o `X-Robots-Tag`).

Los valores por defecto de proporción y tolerancia son puntos de partida
ajustables. Google no publica un porcentaje de lastmod repetido ni una
tolerancia en días.

## Requisitos

Python 3.9 o superior y `requests` (ver `requirements.txt`). El HTML se lee
con el parser de la biblioteca estándar.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/sitemap-lastmod-audit.git
cd sitemap-lastmod-audit
pip install -r requirements.txt
```

## Uso

**1. Audita el archivo.** Sin `--verify`, solo se lee el sitemap.

```bash
python sitemap_lastmod_audit.py --file examples/sitemap-exemplo.xml
```

Salida real con el ejemplo ficticio (example.com) en `examples/`:

```
=== sitemap-lastmod-audit: examples/sitemap-exemplo.xml ===
10 URL(s) em 1 sitemap(s) | com lastmod: 9 (90%) | URLs repetidas no sitemap: 0
lastmod mais antigo: 2025-11-02 | mais recente: 2031-01-01 | hoje (UTC): 2026-09-28

ATENÇÃO  sitemap inteiro: 5 de 8 URLs (62%) com o mesmo lastmod 2026-09-20T08:00:00Z (sinal de lastmod gerado no build)

FAIL  lastmod fora do formato W3C Datetime: 1
  https://example.com/blog/tinta-lavavel/
      lastmod fora do formato W3C Datetime: '14/03/2026'

FAIL  lastmod no futuro: 1
  https://example.com/blog/rejunte/
      lastmod no futuro: 2031-01-01

ATENÇÃO  sem <lastmod>: 1 URL(s)
  https://example.com/contato/

(Sem --verify: só checagens do arquivo. Use --verify --sample N para comparar com as páginas.)

Resumo: FAIL 2 | ATENÇÃO 6 | URLs sem problema: 2 de 10
```

**2. Compara con las páginas en vivo.** Una ejecución real contra
lucasferrazseo.com:

```bash
python sitemap_lastmod_audit.py https://lucasferrazseo.com/sitemap_index.xml --verify --sample 10 --show 5
```

```
=== sitemap-lastmod-audit: https://lucasferrazseo.com/sitemap_index.xml ===
325 URL(s) em 14 sitemap(s) | com lastmod: 324 (100%) | URLs repetidas no sitemap: 1
  ATENÇÃO  URL listada mais de uma vez: https://lucasferrazseo.com/blog/seo-estrategico/posicionamento-no-google/
lastmod mais antigo: 2026-06-21 | mais recente: 2026-09-28 | hoje (UTC): 2026-09-28

ATENÇÃO  https://lucasferrazseo.com/llms-sitemap.xml: 7 de 7 URLs (100%) com o mesmo lastmod 2026-09-28T03:04:15Z (sinal de lastmod gerado no build)
ATENÇÃO  https://lucasferrazseo.com/llms-sitemap.xml: todas as 7 URLs têm o lastmod igual ao do sitemap index (2026-09-28T03:04:15+00:00)

ATENÇÃO  sem <lastmod>: 1 URL(s)
  https://lucasferrazseo.com/locations.kml

Verificação ao vivo: amostra de 10 URL(s), tolerância 2 dia(s)
  200, indexável e com canonical própria: 10 | com data para comparar: 10 | lastmod coerente com a página: 10
  10 URL(s) com header Last-Modified fora da tolerância, mas com data própria coerente na página (header de cache, informativo)

Resumo: FAIL 0 | ATENÇÃO 15 | URLs sem problema: 317 de 325
```

Las páginas de la muestra eran coherentes con su propio `dateModified`; el
encabezado `Last-Modified` reflejaba la hora de la caché, por eso solo
aparece como dato informativo. Y una ejecución contra lucasferraz.com,
abreviada:

```
=== sitemap-lastmod-audit: https://lucasferraz.com/sitemap.xml ===
58 URL(s) em 1 sitemap(s) | com lastmod: 58 (100%) | URLs repetidas no sitemap: 0
lastmod mais antigo: 2026-09-22 | mais recente: 2026-09-27 | hoje (UTC): 2026-09-28

ATENÇÃO  sitemap inteiro: 40 de 58 URLs (69%) com o mesmo lastmod 2026-09-23 (sinal de lastmod gerado no build)

Verificação ao vivo: amostra de 10 URL(s), tolerância 2 dia(s)
  200, indexável e com canonical própria: 10 | com data para comparar: 1 | lastmod coerente com a página: 1

  9 URL(s) da amostra sem data nenhuma na página nem no header para comparar:
    https://lucasferraz.com/blog/profundidade-de-clique/
    ...
```

Aquí la fecha repetida es un día real de publicación de un lote de
artículos, así que la advertencia es una invitación a revisar, no una
prueba de un problema. La muestra también indica que la mayoría de las
páginas no declara ninguna fecha de modificación que la herramienta pueda
comparar.

**3. Guarda una fila por URL.** El CSV tiene la URL, el sitemap, el
lastmod, el lastmod del índice, el estado, el destino de la redirección, la
canonical, el noindex, las tres fechas de la página, la mayor divergencia y
los problemas encontrados.

```bash
python sitemap_lastmod_audit.py https://example.com/sitemap.xml --verify --csv lastmod.csv
```

**4. Úsala en CI/CD.**

```bash
python sitemap_lastmod_audit.py https://example.com/sitemap.xml --strict   # código de saída 1 se houver ATENÇÃO ou FAIL
```

## Preguntas frecuentes

**¿Google exige `<lastmod>`?**
No. La documentación de Google lo trata como opcional y dice que se usa
cuando es preciso de forma consistente. La publicación de junio de 2023
también dice que está bien omitirlo en páginas donde el software no puede
saber la fecha real de modificación.

**¿Está mal que muchas URL compartan la misma fecha?**
No siempre. Un lote publicado el mismo día compartirá la fecha. La
advertencia existe porque un sitemap en el que casi todas las URL llevan la
fecha del build es la forma más común en que lastmod deja de coincidir con
la realidad. Revisa algunas de las páginas listadas antes de cambiar nada.

**¿Por qué el encabezado `Last-Modified` no cuenta como divergencia?**
En páginas de CMS detrás de una caché, ese encabezado suele indicar cuándo
se generó la caché. Cuando la página declara su propia fecha (JSON-LD o meta
etiqueta), esa fecha prevalece. El encabezado solo cuenta cuando es la
única fecha disponible.

**¿Corregir lastmod hará que Google rastree o indexe mis páginas más rápido?**
La herramienta no promete eso. Comprueba si el sitemap es coherente con las
páginas; cómo y cuándo rastrea un buscador es decisión suya.

## Limitaciones

La herramienta no ejecuta JavaScript, así que no ve una fecha insertada en
la página después de la carga. Compara lo que declara el sitemap con lo que
declara la página; no puede saber cuándo cambió realmente el texto. Un
`<lastmod>` con solo la fecha se compara a nivel de día. La muestra es
aleatoria: ejecútala más de una vez, o aumenta `--sample`, antes de sacar
conclusiones sobre un sitemap grande.

## Metodología

La herramienta generaliza una lección interna de
[lucasferrazseo.com](https://lucasferrazseo.com): antes de pedir que se
reindexe una página, confirmar que el sitemap lleva un lastmod real y no la
fecha del último build. La versión pública no tiene ninguna regla
específica de un sitio, y todos los umbrales son parámetros.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é indexação?](https://lucasferrazseo.com/glossario/indexacao/) (entrada del glosario de Lucas Ferraz SEO): qué es la indexación y cuándo una página puede quedar fuera del índice de Google.
- [IndexNow na prática e quem recebe o aviso em 2026](https://lucasferraz.com/blog/indexnow-na-pratica/) (artículo en lucasferraz.com): cómo funciona el protocolo IndexNow, quién participa en 2026 y sus límites.
- [Decaimento de citação em IA e o peso da data](https://lucasferraz.com/blog/freshness-e-decaimento-de-citacao/) (artículo en lucasferraz.com): la antigüedad del contenido citado por IA, el lastmod en Google y Bing y qué cuenta como actualización real.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [sitemap-similarity-check](https://github.com/LucasFerrazSEO/sitemap-similarity-check): Encuentra páginas casi duplicadas y títulos parecidos en un sitemap.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler respetuoso de enlaces internos: páginas huérfanas, profundidad, anclas genéricas, nofollow y redirecciones.
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [website-seo-geo-checklists](https://github.com/LucasFerrazSEO/website-seo-geo-checklists): 20 checklists verificables (307 ítems) para crear y mantener sitios web, cada ítem enlazado a la documentación primaria.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Ver [LICENSE](LICENSE).
