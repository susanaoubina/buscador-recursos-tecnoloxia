# Como decide un buscador?

👉 **Abrir o buscador:** https://susanaoubina.github.io/buscador-recursos-tecnoloxia/

Minibuscador educativo dos meus recursos de Tecnoloxía: 13 webs interactivas, a rúbrica MCRT, as 15 seccións do curso «Robótica Polos Creativos» e 62 videotutoriais de Vimeo (91 recursos).

Non é só un buscador: **ensina como funciona un motor de busca por dentro**. Cada busca mostra os pasos que segue a consulta, o índice que consulta, a fórmula coa que ordena os resultados e o papel dos metadatos.

## Que se pode ver e experimentar

| Parte | Que mostra |
|---|---|
| 1. Que fai co que escribes | A consulta paso a paso: minúsculas e sen acentos, palabras baleiras («de», «a», «para»…), raíz da palabra, corrección de erros e sinónimos. |
| 2. Filtros por metadatos | Busca facetada por tipo, materia, nivel e ferramenta, co número de resultados de cada opción. |
| 3. Resultados ordenados | Puntuación de cada recurso, palabras resaltadas e o botón **«Por que aparece aquí?»**, co cálculo detallado. |
| 4. Por dentro | O **índice invertido** (en que recursos e campos aparece cada palabra), a **fórmula BM25** e para que serven os **metadatos**. |

As opcións permiten **apagar e acender** cada mecanismo e comparar os resultados coa mesma busca:

- **Ordenar por relevancia (BM25)** ou **só contar coincidencias**.
- **Usar os metadatos** ou só o título e a descrición.
- **Reducir á raíz** (sensor = sensores), **sinónimos** (IA = intelixencia artificial) e **corrección de erros** (mecanismso → mecanismo).

## Como funciona

1. **Normalización.** O texto pásase a minúsculas, quítanse os acentos, divídese en palabras e elimínanse as palabras baleiras do galego e do castelán.
2. **Raíz lixeira.** Quítase a terminación de plural (-s, -es) para que «sensor» e «sensores» conten igual.
3. **Índice invertido.** Ao abrir a páxina constrúese un índice: para cada palabra, en que recursos aparece e en que campo (título, etiquetas, metadatos ou descrición).
4. **Corrección.** Se unha palabra non está no índice, búscase a máis parecida coa **distancia de Levenshtein** (como moito dous cambios de letra).
5. **Sinónimos.** Engádense termos equivalentes dun pequeno dicionario, que contan a metade.
6. **Puntuación BM25.** Cada recurso recibe unha puntuación:

```
puntuación = Σ idf(t) · tf·(k1+1) / ( tf + k1·(1 − b + b·L/Lmedia) )
idf(t)     = ln(1 + (N − df + 0,5) / (df + 0,5))        k1 = 1,2   b = 0,75
```

   A frecuencia *tf* está **ponderada por campo**: título ×3, etiquetas e metadatos ×2, descrición ×1.

## Os metadatos de cada recurso

| Campo | Exemplo |
|---|---|
| Tipo | Videotutorial, Web interactiva, Curso Moodle, Rúbrica |
| Materia e nivel | Tecnoloxía e Dixitalización · 2.º ESO |
| Etiquetas | sensores, CAD, robótica |
| Ferramenta | Arduino, mBlock5, FreeCAD, micro:bit |
| Data, serie e licenza | 2026 · CC BY-SA 4.0 |

Os metadatos permiten atopar un recurso aínda que as palabras buscadas non estean no seu título. Por exemplo, coa busca *sensores*, sen metadatos aparecen 10 recursos e con metadatos 33.

## Actividades para o alumnado

A secuencia completa, con sesións, atención á diversidade, rúbrica de avaliación e ficha de catalogación, está na **[situación de aprendizaxe «Quen move os fíos da busca?»](situacion-aprendizaxe.md)**.

1. **Por que gaña este?** Busca *seguidor de liña* e abre «Por que aparece aquí?» nos tres primeiros. Que palabra dá máis puntos e por que?
2. **Contar non é ordenar.** Busca *sensores arduino* nos dous modos. Que cambia na orde? Que palabra é máis rara (idf máis alta)?
3. **O valor dos metadatos.** Busca *sensores* con e sen metadatos. Que recursos desaparecen? Que metadatos lle engadirías a un recurso para que se atope mellor?
4. **O índice.** Mira no índice as palabras *programación* e *LDR*. Por que unha vale máis ca outra en BM25?
5. **Erros e sinónimos.** Busca *inteligencia artificial* (en castelán) e *mecanismso*. Que fixo o buscador para atopar resultados?

## Privacidade e Lei 5/2026

- Todo se calcula **no navegador**. Non se envían as buscas a ningún servidor e non se usan cookies.
- **Non usa intelixencia artificial**: só algoritmos clásicos de recuperación da información (índice invertido, BM25, distancia de Levenshtein). Por iso pódese usar na aula conforme á Lei 5/2026, do 25 de novembro, de educación dixital de Galicia, que só permite nos centros públicos sistemas de IA autorizados pola Consellería (art. 58).
- Non pide contas nin datos persoais ao alumnado.

## Accesibilidade

Páxina en galego (`lang="gl"`), formularios con etiquetas, navegación co teclado (as pestanas móvense coas frechas), ligazón para saltar aos resultados, aviso do número de resultados para lectores de pantalla e bo contraste.

## Engadir recursos

O catálogo está dentro de `index.html`, no bloque `<script type="application/json" id="catalogo">`. Cada recurso ten estes campos:

```json
{"titulo": "...", "url": "...", "descricion": "...", "tipo": "Videotutorial",
 "materia": "Tecnoloxía", "nivel": "2.º ESO", "etiquetas": ["..."],
 "ferramenta": ["..."], "data": "2026", "ano": 2026, "licenza": "CC BY-SA 4.0", "id": 91}
```

O `id` debe ser o número seguinte ao último.

## Créditos e licenza

- Deseño e contidos: **Susana Oubiña Falcón** ([@susanaoubina](https://github.com/susanaoubina)), IES da Illa de Arousa, con axuda de Claude (Anthropic).
- Algoritmo BM25: Robertson e Zaragoza (2009), *The Probabilistic Relevance Framework: BM25 and Beyond*.
- Licenza do buscador: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.gl). Os recursos enlazados manteñen a súa propia licenza.
