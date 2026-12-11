# Skills de Agencify Ads

Skills de trabajo de Google Ads y Meta Ads que tu IA ejecuta en tus cuentas reales: encontrar gasto que no trajo resultados, auditar una cuenta, seguir el ritmo del presupuesto, revisar una página de destino. Cada skill lee los datos a través de Agencify, te muestra lo que cambiaría y espera tu sí antes de cambiar nada.

[English](README.md) · [Português](README.pt-BR.md)

## Qué necesitas

- Una cuenta de Agencify con una cuenta de Meta Ads o Google Ads conectada. [Crea tu cuenta y conecta tu IA](https://www.agencifyapp.com/es/mcp?utm_source=github&utm_medium=skills&utm_content=readme). Puedes empezar con la prueba gratis.
- Claude, Codex o ChatGPT.

Las skills están escritas en inglés. Tu IA responde en el idioma en que escribes.

## Cómo empezar

¿Ya conectaste Agencify a tu asistente? Ya puedes pedir con tus propias palabras. Instalar las skills de abajo agrega el paso a paso de Agencify para cada trabajo.

### Claude Code

Ejecuta estos dos comandos dentro de Claude Code:

    /plugin marketplace add AgencifyApp/ads-skills
    /plugin install agencify-ads@agencifyapp

El plugin trae las skills y la conexión con Agencify. Ejecuta `/mcp`, elige `agencify` e inicia sesión con tu cuenta de Agencify.

### Claude (web y escritorio)

1. Conecta Agencify: en Claude, agrega un conector personalizado con la dirección `https://www.agencifyapp.com/api/mcp` e inicia sesión con tu cuenta de Agencify.
2. Agrega una skill: descarga su carpeta desde `skills/`, comprímela en ZIP y súbela en Customize > Skills > Create skill > Upload a skill. Las skills necesitan la ejecución de código activada.

### Codex

Ejecuta en tu terminal:

    codex plugin marketplace add AgencifyApp/ads-skills
    codex plugin add agencify-ads@agencifyapp

El plugin trae las skills y la conexión con Agencify. Ejecuta `codex mcp login agencify` e inicia sesión con tu cuenta de Agencify.

### ChatGPT

Comprobamos este camino en una cuenta Pro, en ChatGPT en el navegador, en diciembre de 2026. Todavía no comprobamos los planes Free y Plus ni la aplicación de escritorio, y los nombres de las opciones pueden cambiar.

1. Conecta Agencify: en la sección de plugins, agrega un servidor MCP personalizado. Ponle un nombre, pega `https://www.agencifyapp.com/api/mcp` como URL del servidor, elige OAuth y marca la casilla de confirmación. En la pantalla de autorización de Agencify, elige la empresa y el nivel de acceso.
2. Instala la skill que quieres usar: en la pestaña de habilidades de la sección de plugins, créala en el editor y pega el texto de su `SKILL.md`. También aparece una opción para subirla desde tu computadora, que todavía no probamos.
3. Pide con tus propias palabras. ChatGPT sigue la skill instalada y lee los datos a través de Agencify.

## Skills

12 skills en esta versión.

| Skill | Qué hace |
|---|---|
| `audit-google-ads` | Audita la cuenta de Google Ads de un cliente a partir de la Radiografía de Agencify y de una revisión en vivo de las conversiones, por área y con el dinero en juego, y aplica las correcciones que elijas, una por una, después de la vista previa y de tu sí. |
| `audit-meta-ads` | Audita la cuenta de Meta (Facebook e Instagram) de un cliente a partir de la Radiografía de Agencify y de una revisión en vivo del píxel y de los eventos de cada campaña, por área y con el dinero en juego, y aplica las correcciones que elijas, una por una, después de la vista previa y de tu sí. |
| `check-ad-to-page-match` | Revisa, página por página, si la página de destino cumple lo que prometen los anuncios de Google y de Meta, según lo que la Radiografía de Agencify leyó en cada página, y, con tu sí, crea una nueva versión del anuncio escrita para coincidir con la página. |
| `check-creative-fatigue` | Muestra los anuncios de Meta que se están desgastando, cuánto empeoró cada uno frente a sus mejores semanas y frente a los otros anuncios, y, con tu sí, pausa los que tienen otros anuncios activos que los reemplacen. |
| `compare-devices` | Compara el costo por resultado en celular y en computadora, en Google Ads y en Meta, frente a la meta del cliente, y, cuando Agencify encontró un dispositivo que gasta de más en Meta, excluye ese dispositivo con tu sí. |
| `explain-quality-score` | Explica, palabra por palabra, por qué el Nivel de calidad está bajo en Google Ads, según las tres partes que Google evalúa (tasa de clics esperada, relevancia del anuncio y experiencia en la página), según la Radiografía de Agencify, y, con tu sí, crea un nuevo anuncio de búsqueda escrito para esas palabras. |
| `find-wasted-spend` | Encuentra el gasto sin resultados en las cuentas de Google Ads y de Meta de un cliente (términos de búsqueda, palabras clave, anuncios) y, con tu sí, agrega las palabras negativas o pausa los elementos. |
| `mine-search-terms` | Muestra las búsquedas de Google Ads que ya trajeron resultados, más ideas parecidas, que vale la pena convertir en palabras clave, y, con tu sí, las agrega al grupo de anuncios. |
| `review-landing-page` | Revisa las páginas de destino de los anuncios a partir de las verificaciones de la Radiografía de Agencify en cada página (título, oferta, llamada a la acción, prueba, confianza, formulario y contacto en el celular, velocidad medida en el celular) y dice qué cambiar en la página. |
| `spot-anomalies` | Revisa hoy las cuentas de Google Ads y de Meta de todos los clientes en busca de saltos de gasto o de costo por resultado, caídas de resultados e impresiones o clics fuera de lo normal, con la vigilancia de cuentas de Agencify, sin cambiar ninguna campaña. |
| `summarize-the-week` | Resume la última semana de todos los clientes en Google Ads y en Meta, con gasto, resultados y costo frente a la semana anterior y frente a la meta de cada cliente, más las tarjetas abiertas de la Radiografía con más dinero en juego, y, si quieres y lo apruebas, programa el informe por cliente. |
| `track-budget-pacing` | Proyecta dónde cierra el mes el gasto del cliente en Google Ads y en Meta al ritmo de hoy, lo compara con el tope mensual que indicas, calcula el presupuesto diario para llegar a él y, con tu sí, cambia el presupuesto diario de cada campaña. |

Pide con tus propias palabras, por ejemplo "¿Dónde estoy gastando sin resultados en la cuenta de Tienda Aurora?". La IA elige la skill.

## Qué puede cambiar una skill

- La skill muestra la lista de lo que cambiaría, con el antes y el después, y espera tu sí en el chat.
- Cambia solo los elementos que elegiste. Si un paso falla, dice qué elementos cambiaron y cuáles no.
- Cada cambio aparece en el Historial de Agencify.
- Agencify lee y cambia solo las cuentas publicitarias que conectaste, con el acceso que elegiste al conectar: solo lectura o lectura y cambios.

## Privacidad y soporte

- Política de privacidad: [agencifyapp.com](https://www.agencifyapp.com/legal-privacy_policy?utm_source=github&utm_medium=skills&utm_content=readme)
- Ayuda con la conexión: [Cómo conectar tu IA a Agencify](https://www.agencifyapp.com/es/help/articles/guia-tecnica-mcp-agencify?utm_source=github&utm_medium=skills&utm_content=readme)
- Un problema con una skill: [abre un issue](https://github.com/AgencifyApp/ads-skills/issues)

## Licencia

MIT. Consulta el archivo [LICENSE](LICENSE).
