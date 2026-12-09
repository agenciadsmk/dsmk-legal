# Registro de pruebas — DSMK Legal

## v2.4.4 — 2026-12-09

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **262/262** (Codespace, PHP 8.3.6). Con `PUBLIC_KEY` rellena se ejecutan también las pruebas de clave real. |

**Cambio:** solo la clave pública de firma y el número de versión. Sin cambios de código respecto a la 2.4.3.

**Pendiente:** comprobar en una web real que el aviso de actualización aparece con la siguiente versión publicada.

## v2.4.3 — 2026-12-03

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **264/264** (Linux, PHP 8.3) |
| `node tests/e2e/consent.e2e.js` | **46/46** (Chrome del sistema, `--no-sandbox`). El cambio no toca el JS del banner. |

**Nuevas [21]: acceso permanente al panel de cookies e informe (20 pruebas).**

| Qué se prueba | Comprobaciones |
|---|---|
| Detección en el HTML | Botón flotante; enlace a `#dsmk-cookies` y a `#dsmkc-ajustes`; clase `dsmkc-open-settings` en cualquier elemento; atributos sin comillas (HTML minificado). No cuentan el CSS, las cadenas de JavaScript, el enlace a la política ni nombres de clase parecidos. |
| Auditoría con botón | Acceso por botón en todas las páginas; comprobación `settings_access` en verde, con la evidencia; la declaración conserva el texto de versiones anteriores. |
| Botón apagado, sin enlace | «Revisar»; la declaración no menciona ni botón ni enlace, solo la política; baja la puntuación. |
| Botón apagado, enlace en el pie | En verde, por enlace; la declaración dice «enlace permanente» y no «botón permanente». |
| Modos | Mixto, parcial y sin páginas válidas. |
| Auditorías anteriores | Sin el dato no se añade la comprobación; la declaración se guía por el ajuste (botón activado: como antes; apagado: solo la política). |
| Informe | Columna «Acceso al panel», fila con la evidencia y etiqueta «El banner está en todas las páginas». Los dos párrafos del texto del banner, en líneas distintas. El formato del banner, con su nombre. |

**Adaptada:** la web simulada (`tests/php/fixture-site.php`) pinta el botón flotante si el ajuste está activado y, con `$GLOBALS['__settings_link']`, un enlace `#dsmk-cookies` en el pie.

**Web real** (santosysanchez.es, WordPress 7.1.5, PHP 8.3.37, LiteSpeed Cache 7.9.4 con Redis, Rank Math, tema propio sin constructor, 03-12-2026): instalación de la 2.4.3 sobre la 2.4.2 con `wp plugin install --force`; se conservan los ajustes y el histórico.
- **Con el botón flotante apagado y enlace en el pie** (2.4.2): 94/100 (21 ✔ / 3 ! / 0 ✘). La declaración decía «botón permanente» y el informe, «Botón permanente: No».
- **Con el botón encendido** (2.4.3, auditoría desde el panel, «Solo desde el servidor»): **96/100 (23 ✔ / 2 ! / 0 ✘)**, 7 páginas. Comprobación nueva en verde: «Botón flotante en las 7 páginas analizadas». Las dos «a revisar» son el aviso legal y la privacidad con texto propio.
- **Informe:** columna «Acceso al panel» con «botón» en las 7 páginas; fila «Acceso permanente al panel (páginas analizadas)»; formato «Caja flotante abajo a la izquierda»; el texto del banner con sus dos párrafos separados; declaración con «desde un botón permanente y desde la propia política».
- El botón flotante abre el panel y Escape lo cierra. Sin errores en la consola. El registro de errores de PHP no recoge ninguno del plugin.

**Pendiente:** escaneo desde el navegador («Ejecutar auditoría completa») y ventana de incógnito en la web real; el caso «botón apagado y enlace en el pie» solo está probado con la web simulada.

## v2.4.2 — 2026-11-26

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **244/244** (Windows 11, PHP 8.3; las dos de `make-update-json` ya pasan también en Windows) |
| `node tests/e2e/consent.e2e.js` | No ejecutada: este equipo no tiene Playwright. El cambio no toca el JS del banner. |

Nuevas [20]: título por defecto «Otras condiciones» sin tocar nada y también con ajustes guardados antes de la 2.4.2 (sin la clave); título propio; título vacío = texto sin título; sin texto adicional no sale el título; privacidad con el título por defecto («8. Información adicional…» y «9. Cambios») y sin título («8. Cambios»); un ajuste de título por documento; banner sin «Inc..» con un proveedor que acaba en punto, también con un texto propio con «{terceros}.»; sin punto final en el proveedor la frase sigue terminando en punto.

**Staging** (new.lamarichapu.es, WooCommerce + Elementor Pro + TranslatePress, 26-11-2026): instalación manual de la 2.4.2 sobre la 2.4.1 (Plugins › Subir › Reemplazar); se conservan todos los ajustes.
- Textos adicionales: los títulos nuevos salen con el valor de siempre («Otras condiciones»; privacidad, «8. Información adicional…»). Con el de cookies vacío, la frase con el enlace al formulario de contacto va al final del apartado 6, sin título.
- Banner: «Pueden instalarlas: Automattic Inc.» con un solo punto. Panel «Configurar» con las tres categorías detectadas.
- Checkout con sus dos formas de pago y formulario de contacto con reCAPTCHA (técnica) sin consentimiento. Sin errores del plugin en la consola.
- Auditoría (servidor): **82/100 (18 ✔ / 10 ! / 0 ✘)**, igual que con la 2.4.1.

**Pendiente:** e2e en un equipo con Playwright.

## v2.4.1 — 2026-11-12

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **233/233** |
| `node tests/e2e/consent.e2e.js` | **46/46** |

Nuevas [19]: con TranslatePress en español no se retraducen las cadenas de `dsmk-legal`; las de otros dominios no se tocan; en inglés decide TranslatePress; se respeta un `true` previo.

## v2.4.0 — 2026-11-12

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **229/229** |
| `node tests/e2e/consent.e2e.js` | **46/46** (Chrome del sistema, `--no-sandbox`) |

**Nuevas [18]: webs que no venden en línea y cabeceras de seguridad (12 pruebas).**

| Qué se prueba | Comprobaciones |
|---|---|
| Automático | Sin pasarelas activas, no vende en línea; con una activa, sí. |
| Auditoría | Sin venta en línea: «Tienda: la web no vende en línea» en verde y sin exigir desistimiento online. Con venta en línea y sin condiciones: siguen el rojo y el ámbar de la 2.3.0. |
| Forzado | «No» gana a las pasarelas activas; «Sí», a su ausencia. El ajuste solo admite auto / si / no. |
| Cabeceras | Las cinco con HTTPS; sin Content-Security-Policy; respeta las que ya envía el servidor; sin HSTS en HTTP; el filtro permite quitar una; desactivadas por defecto. |

**Adaptada [11]:** los textos adicionales de la privacidad salen como «8. Información adicional sobre los tratamientos», antes de «9. Cambios en esta política»; sin textos adicionales, la numeración no cambia.

**En producción** (activosubastas.com, 12-11-2026): instalación manual de la 2.4.0 sobre la 2.3.0 (Plugins › Subir › Reemplazar), `tienda_venta_online` en «auto» y `cabeceras_seguridad` activado.
- Auditoría completa 10:17 (2.3.0): 87/100 (20 ✔ / 5 ! / 1 ✘).
- Auditoría completa 10:49 (2.4.0): **98/100 (23 ✔ / 1 ! / 0 ✘)**. Tienda: «la web no vende en línea» (0 pasarelas activas). Cabeceras: solo falta CSP (no se envía por diseño). Sin recursos de terceros antes de consentir. El único aviso es «Páginas analizadas correctamente: 9 con error», porque la web está en modo mantenimiento (503 para visitantes).
- Petición anónima a `/politica-de-privacidad/`: llegan X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy y HSTS. Con sesión iniciada, la política muestra «8. Información adicional sobre los tratamientos» y «9. Cambios en esta política».

## v2.3.0 — 2026-11-07

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **216/216** |
| `node tests/e2e/consent.e2e.js` | **46/46** |
| Pestaña Herramientas renderizada (tarjeta de actualizaciones, clave como contraseña) | OK |
| En una copia temporal: `make-signing-key` → `build.sh` → `make-update-json` → validación con la clave que escribió el script en el plugin | OK (copia borrada) |

**Nuevas [17]: actualizador (49 pruebas).**

| Qué se prueba | Comprobaciones |
|---|---|
| Firma | La firmada con la clave de DSMK es válida. Se rechaza: sin firma, con otra clave (servidor comprometido), con la huella cambiada y con la versión cambiada. |
| JSON | Se rechaza: sin SHA-256, con descarga http, de otro plugin o con una versión que no es X.Y.Z. El changelog se limpia. |
| URL | GitHub Pages por defecto; http rechazada; servidor propio; en multisite se ignora el ajuste del subsitio. |
| Comprobación de WordPress | Aviso con la huella junto al paquete. Caché. Tras actualizarse sola no se vuelve a ofrecer la misma versión. Con la misma versión, sin aviso pero con el interruptor de automáticas. Servidor caído y caché del error. |
| Detalles | Muestra versión y changelog, `external`; no toca otros plugins. |
| Descarga | ZIP verificado (sin depender de la caché del JSON). ZIP alterado: no se instala y se borra el temporal. Sin huella: falla cerrado, sin descargar. Otros plugins: sin peticiones extra. |
| Carpeta | La normal no se toca; otros plugins tampoco; en `dsmk-legal-main/` se respeta la carpeta. |
| Clave | Sin clave no se envía nada. Con clave, solo al host del JSON y sin redirecciones; nunca a otro host. |
| Exportación e importación | La clave, la URL y las automáticas ni se exportan ni se importan, y la clave no sale en el briefing de IA. |
| Automáticas | Por defecto solo para este plugin; en multisite manda la red; desactivadas, manda WordPress. |
| «Comprobar de nuevo» | Consulta también nuestro servidor, una vez por petición. |
| `Update URI` y clave pública | `Update URI` presente. La clave pública es vacía o válida; vacía = no se acepta ninguna actualización. |
| `make-update-json` | JSON firmado aceptado por el actualizador, con el changelog en HTML. Se niega con URL http, con un ZIP de otra versión, sin clave de firma, con una clave que no es la pareja de la del plugin o con `PUBLIC_KEY` vacía. |

**Revisión independiente:** encontró 11 problemas (2 altos, 4 medios y 5 bajos); están corregidos y cubiertos por estas pruebas. El detalle está en el CHANGELOG.

**Fallos encontrados en esta ronda:**
- Dos pruebas de `make-update-json` fallaron hasta que existió la entrada 2.3.0 del CHANGELOG. Es el comportamiento esperado: no publica una versión sin documentar.
- El stub `wp_kses_post` no filtraba nada; ahora quita `<script>`/`<style>`, como el real.

**Pendiente (no automatizable aquí):**
- La primera publicación real (`v2.3.0`).
- En staging, comprobar el aviso y la actualización con un clic de 2.3.0 a 2.3.1.
- La 2.2.1 y anteriores no tienen actualizador: la 2.3.0 se instala a mano una vez en cada web.

## v2.2.1 — 2026-11-06

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **167/167** |
| `node tests/e2e/consent.e2e.js` | **46/46** |

**Nuevas [16]: convivencia con «DSMK Cookies» 1.0.0.**
- `DSMKC_DB_VERSION` = «2» en el archivo principal.
- Importa titular, NIF y domicilio sin pisar campos ya rellenos.
- Quita las claves anidadas y la exportación sale limpia.
- No toca nuestra propia tabla.
- En la tabla de DSMK Cookies, una sola consulta rellena categorías y versión sin tocar la acción.

**Fallo encontrado:** la primera versión de la prueba de `DSMKC_DB_VERSION` leía la constante del bootstrap de pruebas en vez de la del plugin. Ahora lee `dsmk-legal.php`.

## v2.2.0 — 2026-11-04

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **160/160** |
| `node tests/e2e/consent.e2e.js` | **46/46**, 0 errores JS |
| `php -l` en todos los archivos (PHP 8.3) | Sin errores |
| Docblocks con `@since` en todas las funciones (tokenizer) | 0 pendientes |
| Llamadas de traducción fuera de funciones (tokenizer) | 0 |
| `bin/build.sh` (ZIP sin archivos de desarrollo) | OK |

**Nuevas [15]: revisión de seguridad.**

| Hallazgo | Qué se comprueba |
|---|---|
| Flags de constructores visuales | `?bricks=1` de un anónimo no desactiva el bloqueo; el de un editor sí. |
| Token de escaneo efímero | Sin escaneo en curso no hay token válido; durante el escaneo sí; se reutiliza mientras dura; ya no se guarda en `dsmkc_data`. |
| Escaneo en navegador | El nonce sin sesión no sirve; el token del servidor no vale en la URL. |
| Peticiones del escáner | Parámetro anticaché. |
| Redirecciones | Se siguen las del mismo dominio (http→https, www) con `redirection = 0`; la redirección a otro dominio no se sigue. |
| Ajustes | Las barras invertidas del CSS se conservan; un array en un campo de texto, número o selección no provoca avisos. |
| Registro: validación | Id con `\n` final rechazado; servicios recortados y valores no escalares ignorados sin avisos. |
| Registro: errores y límite | 500 si la base de datos falla; límite por IP completa que no afecta a otra IP del mismo /24; IP guardada anonimizada. |
| Consent Mode | Avanzado: Google libre y el píxel de Meta bloqueado. Básico: GTM bloqueado. Patrones de `<img>` separados. |
| Elementos sin clasificar | Tope de 200. |

**Nuevas E2E (navegador real).**
- [10] Contenido insertado después de cargar la página:
  - Iframe con insertAdjacentHTML bloqueado y sin cookie.
  - Píxeles `<img>` (insertAdjacentHTML y patrón jQuery) sin `src` y sin cookie.
  - Al aceptar, se activan.
- [11] El registro responde 500: la prueba queda pendiente en el navegador; en la siguiente página se reenvía y la cola se vacía.

**Fallos encontrados en esta ronda:**
- Un hallazgo del revisor se confirmó con una prueba que falló: un píxel `<img>` insertado por innerHTML se descargaba antes de que el MutationObserver pudiera actuar. Se ha resuelto filtrando la cadena HTML. La prueba [10] lo cubre.
- Durante esta ronda también fallaron y se corrigieron dos ajustes de las pruebas: un transient que quedaba de la sección [14] y un nombre de variable duplicado.

**Pendiente (no automatizable aquí):** prueba en una web real de staging con caché de página activa. Comprobar que, tras «Escanear la web», una ventana de incógnito sigue viendo el banner y ningún rastreador.

## v2.1.1 — 2026-11-04

- Arranque movido a `init` (prioridad 0) para evitar el aviso de traducciones cargadas antes de tiempo (WP 6.7+).
- Comprobación estática con tokenizer: ninguna llamada de traducción fuera de funciones.
- PHP 137/137 · E2E 40/40.

## v2.1.0 — 2026-11-04

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **137/137** |
| `node tests/e2e/consent.e2e.js` | **40/40**, 0 errores JS |
| Render de las 13 pestañas del panel (stubs) | OK |
| Informe técnico (`tests/php/render-report.php`) | 12 secciones, 8 páginas A4, sin avisos PHP |

Nuevas [14] con una web simulada (`tests/php/fixture-site.php`): análisis de página (0 fugas tras el bloqueador, banner, cookies del servidor técnicas frente a no técnicas, formularios con y sin información de privacidad ignorando el buscador, campos personales, Google Fonts y recursos de terceros sin contar lo bloqueado, enlace legal que falta en el pie); auditoría completa (servicios con el escáner, usuario, origen, puntuación, comprobaciones de configuración y de auditoría, estados, áreas); **fuga real simulada** (píxel de Meta sin bloquear + cookie _ga) detectada como «no cumple»; histórico (orden, consulta por ID, detalle solo en las 10 últimas); puntuación; declaración y el informe sin referencias a Kit Digital, Red.es ni Cámara de Comercio.

Fallos encontrados en esta ronda: ninguno en el plugin (dos expectativas de la prueba ajustadas). Concordancia de plural corregida («Faltan 1 enlaces»).

## v2.0.1 — 2026-11-04

| Suite | Resultado |
|---|---|
| `php tests/php/run-tests.php` | **119/119** |
| `node tests/e2e/consent.e2e.js` | **40/40**, 0 errores JS |
| Render de las 13 pestañas del panel (stubs) | OK |

Nuevas [13]: creación automática desactivada por defecto y al guardar; migración desde 2.0.0 una sola vez; el importador no la activa; detección de páginas existentes («Aviso legal», «Política de Privacidad», «Condiciones generales de venta» sin confundirla con términos de servicio); «crear las que faltan» no duplica; botón por documento; asignar sin sustituir conserva el texto; sustituir guarda copia y desactiva Elementor solo en esa página; no asigna páginas inexistentes. Panel: botones por documento, sugerencia preseleccionada y contador de páginas a crear.

## v2.0.0 — 2026-11-04

Entorno: PHP 8.3.6 (CLI), Node 22, Chromium (Playwright). Clases reales del plugin con funciones de WordPress simuladas (`tests/php/bootstrap.php`, con filtros reales y creación de páginas en memoria) y web de prueba con rastreadores locales que instalan cookies reales (`tests/e2e/router.php`).

| Suite | Resultado |
|---|---|
| Sintaxis PHP (`php -l`, 19 archivos) | OK |
| Sintaxis JS (`node --check`, 3 archivos) | OK |
| `php tests/php/run-tests.php` | **105/105** |
| `node tests/e2e/consent.e2e.js` | **40/40**, 0 errores JS |
| Render de las 13 pestañas del panel (stubs) | OK, sin errores |

### Nuevo en 2.0 (pruebas [8]–[12])

- **Documentos**: por defecto aviso, privacidad y cookies; al activar términos, condiciones y desistimiento se crean solo sus páginas, con su shortcode, asignadas en ajustes; idempotente; privacidad asignada a WordPress; condiciones asignadas como términos de WooCommerce; modo externo no crea página; otros plugins pueden registrar documentos; el pie solo enlaza documentos activos.
- **Términos de servicio**: B2B (intereses de demora, límite de responsabilidad, sin desistimiento) frente a consumidores (14 días, excepción art. 103.a); cesión frente a licencia; portfolio; jurisdicción.
- **Condiciones de venta**: formas de pago, plazo de desistimiento ampliado, gastos de devolución, garantía de 3 años, entrega máxima de 30 días, excepciones, enlace a desistimiento, sin enlace ODR.
- **Desistimiento**: formulario modelo del anexo B; botón por email; sustitución por el formulario del plugin de desistimiento vía `dsmkc_withdrawal_form`.
- **Herramientas**: extracción de JSON de una respuesta de IA; «solo campos vacíos»; normalización; descarte de valores no permitidos; IDs de página y campos desconocidos ignorados e informados; importación de JSON de 1.x; exportación; briefing IA con tipos, valores permitidos e instrucciones; autodetección de NIF, titular, forma jurídica, datos registrales (aviso legal hecho con Elementor), dirección y pasarelas de WooCommerce; aplicación selectiva.

### Fallo encontrado y corregido en esta ronda
- La autodetección pegaba los párrafos al quitar el HTML («Taller Ejemplo SLUNIF: …») y detectaba mal titular y NIF. Corregido insertando saltos de línea entre bloques.

### Pendiente (no ejecutable en este entorno)
- **Instalación real en WordPress** (activación, sustitución de DSMK Cookies, creación de páginas reales, panel completo, escáner por loopback, cron). Hacerla en staging antes del despliegue.
- Probar con Elementor Pro, WP Rocket / LiteSpeed, TranslatePress y WooCommerce reales.
- Integración con el plugin de desistimiento de Arturo (contrato definido en `CLAUDE.md`).

## v1.0.0 — 2026-11-04 (DSMK Cookies)

PHP 59/59, navegador 40/40. Ver CHANGELOG.
