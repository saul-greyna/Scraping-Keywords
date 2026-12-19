# Scraping Keywords

> Herramienta SEO de investigación de palabras clave que compara sugerencias de Google Autocomplete con búsquedas reales de e-commerce, generando reportes comparativos en Excel.

[![GitHub issues](https://img.shields.io/github/issues/saul-greyna/Scraping-Keywords?style=flat-square)](https://github.com/saul-greyna/Scraping-Keywords/issues)
[![GitHub stars](https://img.shields.io/github/stars/saul-greyna/Scraping-Keywords?style=flat-square)](https://github.com/saul-greyna/Scraping-Keywords/stargazers)
[![GitHub license](https://img.shields.io/github/license/saul-greyna/Scraping-Keywords?style=flat-square)](https://github.com/saul-greyna/Scraping-Keywords/blob/main/LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-ES6+-339933?logo=node.js)](https://nodejs.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.60-2ead33?logo=playwright)](https://playwright.dev/)

---

## Tabla de contenidos

- [Acerca del proyecto](#acerca-del-proyecto)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Flujo de ejecución](#flujo-de-ejecución)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Archivos generados](#archivos-generados)
- [Interpretación de resultados](#interpretación-de-resultados)
- [Historial de versiones](#historial-de-versiones)
- [Contribución](#contribución)
- [Licencia](#licencia)

---

## Acerca del proyecto

**Scraping Keywords** es una herramienta SEO que automatiza la investigación de palabras clave. Scrapa las sugerencias de Google Autocomplete para keywords de productos y las compara con datos reales de búsqueda del e-commerce, identificando oportunidades de SEO.

### Flujo general

1. Carga productos y keywords desde un archivo XLSX
2. Scrapa sugerencias de Google Autocomplete con 4 variantes de búsqueda
3. Carga un reporte de búsquedas reales del e-commerce
4. Compara ambas fuentes usando normalización de texto
5. Genera reportes Excel con análisis detallado

---

## Características

- **4 variantes de búsqueda por keyword:**
  - `directo` — Búsqueda simple
  - `directo_click` — Con clic en posición 0 del cursor
  - `wildcard_inicio` — `*keyword`
  - `wildcard_extremos` — `*keyword*` con clic en posición 1
- **Normalización inteligente de texto** — Acentos, espacios, números, caracteres especiales
- **3 tipos de análisis:**
  - **Coincidencias** — Búsquedas reales presentes en sugerencias Google
  - **Ausencias** — Búsquedas reales NO capturadas por Google
  - **Oportunidades** — Sugerencias Google no buscadas internamente
- **Consolidación por producto** — Resultados agrupados por categoría
- **Exportación multi-hoja** — Reportes Excel con hojas separadas por tipo de análisis

---

## Tecnologías

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Node.js | ES6 Modules | Runtime |
| Playwright | ^1.60.0 | Automatización de navegador para autocomplete |
| XLSX | ^0.18.5 | Lectura/escritura de archivos Excel |

No hay variables de entorno ni credenciales: el scraper no llama a la API de
Google, conduce un navegador real contra la interfaz de autocompletado. Por eso
no se usa `dotenv` ni `googleapis`.

---

## Estructura del proyecto

```
Scraping Keywords/
├── README.md
├── package.json                    # ES6 modules
├── scripts/
│   └── index.js                    # Punto de entrada principal
├── app/
│   ├── scraper/
│   │   └── googleScraper.js        # Scraper con 4 variantes
│   ├── keywords/
│   │   ├── saveKeywords.js         # Guardado JSON + resumen
│   │   └── keywords-*.json         # 40+ archivos históricos
│   ├── inputs/
│   │   ├── loadProductKeywordsFromXlsx.js
│   │   └── loadSearchReportFromXlsx.js
│   ├── outputs/
│   │   ├── saveResultsToXlsx.js    # Salida sugerencias
│   │   └── saveComparisonToXlsx.js # Salida comparación
│   └── compare/
│       └── compareSearchReportWithSuggestions.js
├── data/
│   ├── Productos keywords relacionadas.xlsx    # Input: productos + keywords
│   └── BARRA DE BUSQUEDAS MAYO.xlsx           # Input: búsquedas reales
└── output/
    ├── json/                       # JSONs individuales por keyword
    └── xlsx/                       # Reportes Excel generados
```

---

## Flujo de ejecución

```
1. XLSX Productos y Keywords
        │
        ▼ loadProductKeywordsFromXlsx
2. Scraper Google Autocomplete (4 variantes)
        │
        ▼ scrapeSuggestions
3. Sugerencias obtenidas
        │
        ├──► saveResultsToXlsx → productos-keywords-resultados.xlsx
        │
        ▼ loadSearchReportFromXlsx
4. XLSX Reporte Búsquedas Reales
        │
        ▼ compareSearchReportWithSuggestions
5. Análisis comparativo (normalización)
        │
        ▼ saveComparisonToXlsx
6. comparacion-busquedas-vs-sugerencias.xlsx
```

---

## Requisitos previos

- Node.js (con soporte ES6 Modules)
- npm
- Conexión a internet

---

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/saul-greyna/Scraping-Keywords.git
cd "Scraping Keywords"

# Instalar dependencias
npm install
```

---

## Uso

```bash
# Ejecutar flujo completo
node scripts/index.js
```

**Duración estimada:** Depende de la cantidad de productos y keywords (puede tomar horas).

---

## Archivos generados

### `productos-keywords-resultados-*.xlsx`

| Hoja | Contenido |
|------|-----------|
| `Producto` | Resumen por categoría con keywords sugeridas |
| `Detalles` | Listado completo de sugerencias |

### `comparacion-busquedas-vs-sugerencias-*.xlsx`

| Hoja | Contenido |
|------|-----------|
| `Resumen` | Estadísticas: coincidencias, ausencias, oportunidades |
| `Coincidencias` | Búsquedas internas presentes en sugerencias Google |
| `Búsquedas sin sugerencia` | Búsquedas reales NO capturadas por Google |
| `Oportunidades` | Sugerencias Google no buscadas internamente |

---

## Interpretación de resultados

### Coincidencias
Búsquedas del e-commerce que coinciden con sugerencias de Google. Indican que el SEO actual está alineado con lo que los usuarios buscan.

### Ausencias
Búsquedas reales que NO aparecen como sugerencias de Google. **Oportunidad de SEO:** crear contenido optimizado para estas palabras.

### Oportunidades
Sugerencias de Google que los usuarios NO buscan internamente. **Oportunidad de contenido:** crear páginas o categorías para capturar este tráfico.

---

## Historial de versiones

| Versión | Cambio principal |
|---------|------------------|
| v1.0.0 | Scraper básico de sugerencias |
| v1.0.1 | Agregado repositionamiento de cursor |
| v1.0.2 | Clic real en posición del cursor |
| v1.0.3 | Sistema de clic con calculatePosition |
| v1.0.4 | Integración con Excel de entrada |
| v2.0.0 | **Módulo de comparación con reporte de búsquedas** |

---

## Consideraciones

- Google puede mostrar diferentes sugerencias según IP/ubicación
- El clic en posición específica afecta significativamente las sugerencias
- La normalización de texto es crucial para comparaciones precisas
- Respetar los Términos de Servicio de Google

### Riesgo aceptado: xlsx se queda en 0.18.5

`npm audit` reporta una vulnerabilidad de severidad **alta** en `xlsx@0.18.5`,
con dos avisos:

- Pollution de prototipos — [GHSA-4r6h-8v6p-xvw6](https://github.com/advisories/GHSA-4r6h-8v6p-xvw6)
- ReDoS — [GHSA-5pgg-2g8v-p4x9](https://github.com/advisories/GHSA-5pgg-2g8v-p4x9)

Por qué sigue así: **no hay parche disponible en npm.** El registro tiene `xlsx`
congelado en `0.18.5`, que fue la última versión publicada allí. `npm audit`
lo confirma con "No fix available". La versión corregida, `0.20.3`, solo se
distribuye desde la CDN de SheetJS, y npm 12 rechaza dependencias remotas por
defecto. Habilitarlas exigiría `allow-remote=all` en el `.npmrc`, que
permitiría descargar tarballs de cualquier URL en cualquier instalación futura
de este proyecto. No compensa para una herramienta local.

Por qué se acepta: el modelo de amenaza real es bajo. Es un script local que
lee los Excel del propio equipo, generados por sus exportaciones internas, y no
hay ninguna ruta por la que una entrada de terceros llegue al parser de `xlsx`.
Ambos avisos necesitan un archivo que ya esté en disco, así que hacen falta que alguien deje un `.xlsx` malicioso en la carpeta de entrada.

Revisitar si:

- La herramienta empieza a leer `.xlsx` procedencia de terceros o descargas
- Se expone como servicio en lugar de ejecutarse en local
- Se acepta el compromiso de `allow-remote` en el `.npmrc`

Para migrar cuando se decida: `npm install --save
https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz`. La API que usa el
proyecto es pequeña y estable entre 0.18 y 0.20 (`utils.aoa_to_sheet`,
`utils.book_append_sheet`, `utils.book_new`, `utils.sheet_to_json`, `readFile`,
`writeFile`), asi que la migración deberia ser directa.

---

## Desarrollo con Docker

La imagen oficial de Playwright ya incluye Chromium y sus dependencias del sistema.

```bash
# La primera vez instala las dependencias npm y ejecuta el análisis
docker compose run --rm app node scripts/index.js
```

Los archivos generados quedan en el bind mount del repositorio (`markdown/`, etc.).

## Contribución

Las contribuciones son bienvenidas. Para cambios grandes, por favor abre un issue primero.

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## Licencia

Distribuido bajo la licencia MIT. Consulta `LICENSE` para más información.

---

**Desarrollado por [Saul Greyna](https://github.com/saul-greyna)**
