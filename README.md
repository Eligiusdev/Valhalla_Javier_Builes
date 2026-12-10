# Valhalla

- **Nombre:** Javier Stiven Builes Echeverry
- **Clan:** Richie
- **Cohorte:** 8 Plus

## Enlaces del proyecto

- [Repositorio en GitHub](https://github.com/Eligiusdev/Valhalla_Javier_Builes)
- [Sitio publicado](https://eligiusdev.github.io/Valhalla_Javier_Builes/)

## Capturas de pantalla

### Vista móvil — 375 px

![Sitio Valhalla en vista móvil de 375 px](assets/screenshots/mobile-375.png)

### Vista escritorio — 1440 px

![Sitio Valhalla en vista de escritorio de 1440 px](assets/screenshots/desktop-1440.png)

### Validador W3C

Captura de Nu Html Checker (vnu 26.12.10) validando el HTML de esta entrega. El reporte indica que el documento valida según los esquemas especificados, sin errores ni avisos.

![Informe de Nu Html Checker para index.html](assets/screenshots/w3c-validator.png)

## Integración mediante Pull Request

- [Pull Request de corrección y documentación](https://github.com/Eligiusdev/Valhalla_Javier_Builes/pull/1)

## Decisiones técnicas

1. **HTML semántico:** uso `header`, `nav`, `main`, `section`, `article` y `footer` para que las regiones y los testimonios tengan un propósito reconocible. Las preguntas usan `details` y `summary`, que permiten abrir y cerrar respuestas sin JavaScript.
2. **Composición:** CSS Grid organiza las secciones de dos columnas y las tarjetas en escritorio; Flexbox alinea la navegación, formularios y contenido de las tarjetas. El layout propio pasa a dos columnas desde 913 px.
3. **Interacción sin JavaScript:** el menú móvil y las FAQ usan `details`; los tres indicadores de testimonios enlazan a sus IDs y los testimonios se desplazan horizontalmente en pantallas pequeñas. Los formularios usan validación nativa del navegador; no hay backend para almacenar o enviar suscripciones.

## Plus realizados

- **Plus A — Tailwind CSS v3:** se usa la versión 3.4.17 desde CDN únicamente en la sección de precios. Se desactiva Preflight para preservar los estilos vanilla del resto del sitio y se extienden los colores y la fuente del sistema de diseño.
- Los planes Básico, Pro y Empresa cuestan 40, 70 y 110 USD por repositorio al mes, respectivamente; Pro se destaca visualmente. Cada plan muestra tres beneficios y enlaza a las preguntas frecuentes.

## Uso de IA

Se utilizó IA como apoyo puntual para revisar los problemas señalados en la retroalimentación, contrastar el HTML con el contenido del enunciado y proponer correcciones acotadas de marcado, estilos y documentación. Las modificaciones se revisaron contra los requisitos y el código del proyecto; la IA no generó la entrega completa. Los fragmentos de instrucciones usados, la respuesta aplicada y una reflexión están en [PROMPTS.md](./PROMPTS.md).

## Retos y soluciones

- **Diseño adaptable sin JavaScript:** el menú cambia entre navegación móvil y de escritorio con CSS y `details`; los testimonios usan enlaces con fragmentos y desplazamiento horizontal en móvil.
- **Aislar el framework del CSS propio:** Tailwind se limita a precios y se carga sin Preflight para evitar que su reset cambie las demás secciones.
- **Accesibilidad y consistencia:** se corrigieron el ID duplicado, los enlaces a secciones inexistentes y los textos de plantilla; los formularios conservan etiquetas accesibles y controles de foco visible.

## Cumplimiento ISO-7Q

No se declara cumplimiento de ISO-7Q: el enunciado no especifica una norma verificable ni sus criterios de conformidad, por lo que no es posible afirmar que el sitio esté certificado o cumpla requisitos no definidos.
