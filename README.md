<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="🚀 American-British English Translator"/>

</div>

**FCC Quality Assurance Project**

API que traduce inglés americano y británico en ambas direcciones (vocabulario, ortografía, títulos y formato de hora) y resalta los cambios con `<span class="highlight">`. Corresponde al proyecto "American-British English Translator" del certificado Quality Assurance de freeCodeCamp.

API that translates between American and British English in both directions (vocabulary, spelling, titles and time format) and highlights changes with `<span class="highlight">`. It implements the "American-British English Translator" project of the freeCodeCamp Quality Assurance certificate.

![Node.js](https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=e6edf3)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=e6edf3)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=flat-square&logo=javascript&logoColor=e6edf3)
![Mocha](https://img.shields.io/badge/Mocha-000000?style=flat-square&logo=mocha&logoColor=e6edf3)
![Chai](https://img.shields.io/badge/Chai-000000?style=flat-square&logo=chai&logoColor=e6edf3)
![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-000000?style=flat-square&logo=freecodecamp&logoColor=e6edf3)
[![Tests](https://github.com/AMluisXVI/fcc-project-american-british-translator/actions/workflows/tests.yml/badge.svg)](https://github.com/AMluisXVI/fcc-project-american-british-translator/actions/workflows/tests.yml)
![tests](https://img.shields.io/badge/tests-30%2F30-39d353?style=flat-square&labelColor=000000)

<a id="-características--features"></a>
<img src=".github/readme/s01.svg" width="100%" alt="Características / Features"/>


- Traducción bidireccional: `american-to-british` y `british-to-american`.
- Cubre vocabulario (diccionarios dedicados), ortografía (`color`→`colour`), títulos (`Dr.`→`Dr`) y hora (`12:15`→`12.15`).
- Los cambios se envuelven en `<span class="highlight">` para mostrarlos en el frontend.
- Gestión de mayúsculas en la primera letra del reemplazo y coincidencias por límite de palabra.

- Bidirectional translation: `american-to-british` and `british-to-american`.
- Covers vocabulary (dedicated dictionaries), spelling (`color`→`colour`), titles (`Dr.`→`Dr`) and time (`12:15`→`12.15`).
- Changes are wrapped in `<span class="highlight">` for the frontend to render.
- Handles first-letter capitalization on replacement and word-boundary matches.

<a id="-inicio-rápido--quick-start"></a>
<img src=".github/readme/s02.svg" width="100%" alt="Inicio rápido / Quick Start"/>


```bash
npm install
cp sample.env .env
npm start
```

Luego abre `http://localhost:3000`.

Then open `http://localhost:3000`.

> 💡 El `sample.env` ya incluye `PORT=3000`. Para correr los tests, activa `NODE_ENV=test` en `.env`.
>
> 💡 `sample.env` already includes `PORT=3000`. To run the tests, enable `NODE_ENV=test` in `.env`.

<a id="-configuración--configuration"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Configuración / Configuration"/>


| 🔧 Variable | 📝 Uso / Usage |
|----------|-------------|
| `PORT` | Puerto del servidor (por defecto `3000`) / Server port (default `3000`). |
| `NODE_ENV=test` | Activa el runner de tests y el endpoint `/_api/get-tests`, que freeCodeCamp usa para leer los resultados / Enables the test runner and the `/_api/get-tests` endpoint used by freeCodeCamp to read results. |

<a id="-api"></a>
<img src=".github/readme/s04.svg" width="100%" alt="API"/>


### 📥 POST /api/translate

Traduce un texto en la dirección indicada. / Translates a text in the given direction.

| 🔑 Campo / Field | 📝 Descripción |
|---------------|-------------|
| `text` | Texto a traducir / Text to translate |
| `locale` | `american-to-british` o `british-to-american` |

Request body / Request body:

```json
{"text":"Mangoes are my favorite fruit.","locale":"american-to-british"}
```

Response / Respuesta:

```json
{"text":"Mangoes are my favorite fruit.","translation":"Mangoes are my <span class=\"highlight\">favourite</span> fruit."}
```

Comportamiento adicional / Additional behavior:

- Hora: `12:15` → `12.15` en a→b, y `12.15` → `12:15` en b→a (el tramo completo queda resaltado / the full span is highlighted).
- Títulos: `Dr.` → `Dr`, `Mrs` → `Mrs.` (con/sin punto según la dirección / with/without period depending on the direction).
- Si no hay cambios, `translation` es exactamente / If there are no changes, `translation` is exactly: `Everything looks good to me!`

### ❌ Errores / Errors

| Caso / Case | Respuesta / Response |
|-------------|----------------------|
| Falta `text` o `locale` / Missing `text` or `locale` | `{"error":"Required field(s) missing"}` |
| `text` vacío o no es string / Empty or non-string `text` | `{"error":"No text to translate"}` |
| `locale` inválido / Invalid locale | `{"error":"Invalid value for locale field"}` |

<a id="-tests--pruebas"></a>
<img src=".github/readme/s05.svg" width="100%" alt="Tests / Pruebas"/>


```bash
npm test
```

Necesita `NODE_ENV=test` en `.env`. / Requires `NODE_ENV=test` in `.env`.

Resultado: **24 unit tests + 6 functional tests = 30 passing**.

Result: **24 unit tests + 6 functional tests = 30 passing**.

> 💡 freeCodeCamp lee los resultados vía `/_api/get-tests` cuando el servidor corre con `NODE_ENV=test`.
>
> 💡 freeCodeCamp reads the results via `/_api/get-tests` when the server runs with `NODE_ENV=test`.

---

En cada push y pull request, GitHub Actions ejecuta `npm test` (`.github/workflows/tests.yml`).

On every push and pull request, GitHub Actions runs `npm test` (`.github/workflows/tests.yml`).

<a id="-estructura--file-structure"></a>
<img src=".github/readme/s06.svg" width="100%" alt="Estructura / File structure"/>


| 📄 Archivo / File | 📝 Descripción |
|----------------|-------------|
| `components/translator.js` | Lógica de traducción y resaltado / Translation and highlight logic. |
| `components/american-only.js` | Términos usados solo en EE. UU. / Terms used only in the US. |
| `components/american-to-british-spelling.js` | Diferencias de ortografía a→b / a→b spelling differences. |
| `components/american-to-british-titles.js` | Títulos a→b / a→b titles. |
| `components/british-only.js` | Términos usados solo en Reino Unido / Terms used only in the UK. |
| `routes/api.js` | Endpoint `POST /api/translate` / `POST /api/translate` endpoint. |
| `tests/1_unit-tests.js` | Unit tests del traductor / Translator unit tests. |
| `tests/2_functional-tests.js` | Functional tests del endpoint / Endpoint functional tests. |

<a id="-notas-técnicas--technical-notes"></a>
<img src=".github/readme/s07.svg" width="100%" alt="Notas técnicas / Technical notes"/>


**ES:** Los diccionarios viven en `components/` y la dirección b→a se obtiene invirtiendo los mapeos de spelling y titles en el constructor (`britishToAmericanSpelling`, `britishToAmericanTitles`). Los términos se ordenan de mayor a menor longitud (longest-first) para que "favorite" no colisione con subcadenas, y el reemplazo usa boundaries de palabra (`(?<![A-Za-z0-9])word(?![A-Za-z0-9])`) con preservación de la mayúscula del primer carácter. La API distingue entre `text` ausente (`Required field(s) missing`) y `text` vacío (`No text to translate`).

**EN:** The dictionaries live in `components/` and the b→a direction is derived by inverting the spelling and titles maps in the constructor (`britishToAmericanSpelling`, `britishToAmericanTitles`). Terms are sorted longest-first so "favorite" never collides with substrings, and replacement uses word boundaries (`(?<![A-Za-z0-9])word(?![A-Za-z0-9])`) while preserving the first character's case. The API distinguishes between a missing `text` (`Required field(s) missing`) and an empty `text` (`No text to translate`).

<a id="-enlaces--links"></a>
<img src=".github/readme/s08.svg" width="100%" alt="Enlaces / Links"/>


[![Challenge](https://img.shields.io/badge/Challenge-freeCodeCamp-e6edf3?style=flat-square&logo=freecodecamp&logoColor=e6edf3&labelColor=000000)](https://www.freecodecamp.org/learn/quality-assurance/quality-assurance-projects/american-british-translator)
[![Repo](https://img.shields.io/badge/Repo-GitHub-e6edf3?style=flat-square&logo=github&logoColor=e6edf3&labelColor=000000)](https://github.com/AMluisXVI/fcc-project-american-british-translator)

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=e6edf3"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=e6edf3"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
