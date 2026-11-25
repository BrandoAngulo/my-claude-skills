---
name: listo-ecosystem
description: |
  Arquitectura y contratos de comunicación del ecosistema listo (integrador_recaudo,
  ListoMovil, trunk, app Flutter, web PHP, autoventa).
  Actívala SIEMPRE en estos contextos:
  - Trabajar en cualquier repo del ecosistema: listo_web_backend (trunk), listo_movil_back
    (ListoMovil), listo_movil_front (Flutter), listo_web_frontend (PHP), integrador_recaudo,
    integrador_autoventa
  - Tocar tramas de socket, Parser.next*, ServiciosEnum, SEPAREGISTROS, SEPACAMPOS
  - Consumir o exponer endpoints entre integrador ↔ ListoMovil ↔ trunk
  - Header Port-Mobile, routing GestionOrca, multiempresa/multitenant
  - Interpretar respuestas de trunk: payload.code, code 0, code 170
  - "¿por qué la lista viene vacía?", "¿por qué corrompió los datos sin error?"
  - Errores LIS00, NPE en socket, fsockopen, SocketListo
---

# Ecosistema listo — arquitectura y contratos

Cuatro piezas encadenadas. La regla de oro: **el orden de los campos en la trama ES
el protocolo** — romperlo corrompe datos sin lanzar excepción.

## 1. Mapa

```
integrador_autoventa (Angular)                        app móvil (Flutter, cobradores)
    │ HTTP REST                                           │ HTTP REST (urlPuente)
    ▼                                                     │
integrador_recaudo (:9092 /api/integradorrecaudo) HUB     │
    │ crea BD por empresa en listo                        │
    ↕ HTTP REST WebClient + header Port-Mobile            ▼
ListoMovil (:9598 /api/listomovil) — puente HTTP↔socket
    ↕ socket TCP (tramas)
trunk (Java 21 + Maven, motor multiempresa) — 1 proceso por empresa, 1 puerto TCP c/u
    ↕ JDBC
BD PostgreSQL del cliente (una por empresa)
```

La web PHP (`listo_web_frontend`, vía `SocketListo.php`) y la app Flutter son solo
presentación: **todo el SQL y la lógica de negocio viven en trunk**.

## 2. Repos vigentes

| Repo | Pieza | Nota |
|---|---|---|
| `listo_web_backend` | trunk | sources en `src\` plano; `build.xml`/`nbproject` = remanente Ant, no usar |
| `listo_movil_back` | ListoMovil | Spring Boot; proyecto en subcarpeta `ListoMovil` |
| `listo_movil_front` | app Flutter | proyecto en subcarpeta `listo`; Riverpod + sqflite |
| `listo_web_frontend` | web PHP | multitenant por prefijo `/clienteX` |

El monorepo viejo `listo` es referencia histórica — **no trabajar ahí**. Dentro de él,
`Servidor\Core\listo\`, `Servidor\Core\ListoWS\` y `Cliente\Movil\Android\trunk\`
son código muerto.

## 3. Contratos de comunicación

### integrador → ListoMovil (HTTP)
- `WebClient` **bloqueante**, respuesta siempre `JsonNode` (respuestas dinámicas).
- Header **`Port-Mobile` obligatorio en TODA llamada que involucre un cliente**
  (incluido login: consume el socket). Si falta → NPE genérico `LIS00`.
- Routing por empresa vía **`GestionOrca`** (tabla del integrador):
  `findByNombreByUrl(nombreBaseDatos)` → `urlBaseApi` + `puertoMovil`/`puertoWeb`.
- Auth: token Redis → si null → login → token → `Authorization: Bearer`.

### ListoMovil → trunk (socket TCP)
- Trama: `ServiciosEnum.CODIGO.getCode()` + `ConstantesEnum.SEPAREGISTROS` (`"&"`)
  / `SEPACAMPOS` (`"|"`) → `socketProvider.consumirSocket(trama)` →
  `mensajeError.esExitosa()` → parseo con `Parser` (registros, luego campos).
- trunk parsea con `Parser.nextString()/nextInt()` — los enums solo existen en
  ListoMovil, en trunk no.

### Respuestas de trunk
- **HTTP siempre 200**; el resultado va en `payload.code`.
- `0` = éxito · **`170` = sin resultados → lista vacía, NUNCA excepción**.
- Otros códigos vistos: `1343` (saldo inválido), `1530` (crédito simultáneo),
  `1533` (orden no numérico). NPE en trunk si campos opcionales van vacíos →
  enviar `"N"` (fallback `Constante.VACIO`, nunca el literal `"null"`).

## 4. Regla de protocolo — campos nuevos SIEMPRE al final

El orden de las llamadas `Parser.next*()` en trunk es el orden de la trama que arma
ListoMovil. **Insertar un campo en medio desplaza la lectura de todos los siguientes:
los datos se corrompen sin lanzar ninguna excepción.**

- Campo nuevo → al final de la secuencia `next*()` en trunk Y al final de la trama
  en ListoMovil. Ambos lados en el mismo cambio.
- Nunca reordenar campos existentes.
- Web PHP y app Flutter pegan al mismo trunk: un cambio de protocolo impacta a los dos.

## 5. Errores comunes

| Síntoma | Causa real |
|---|---|
| Lista vacía "inexplicable" | `code 170` es respuesta válida, no error |
| NPE genérico LIS00 | Falta header `Port-Mobile` |
| Datos corridos/corruptos sin excepción | Campo insertado en medio de la trama |
| `"null"` literal guardado en BD | Campo vacío sin fallback `Constante.VACIO` / `"N"` |
| Web PHP: 500 con cuerpo vacío | `SocketListo.php` pone `display_errors=off` |
| Crédito creado pero invisible en la vista | Sucursal ajena — usar la `codigo_sucursal` que devuelve `registrar-cliente` |
| PG17: `trailing junk after parameter` | SQL concatenado sin espacio (`?AND`) — todo fragmento debe terminar en espacio |

## 6. Convenciones que NO se mezclan

`integrador_recaudo` y `ListoMovil` tienen convenciones Lombok/DTO **diferentes**.
Leer el `CLAUDE.md` de cada proyecto antes de escribir código; sus convenciones
tienen prioridad sobre este skill. Puertos, credenciales y entornos de prueba son
locales por máquina — viven en las memorias de cada equipo, no aquí.

## 7. Trabajo en paralelo con otras HU del sprint (lecciones reales)

Varias HU del mismo sprint tocan los mismos archivos de contrato. Estos errores ya
pasaron; revisarlos antes de elegir nombres o números y antes de cerrar un merge.

| Error que ya pasó | Cómo evitarlo |
|---|---|
| Número de servicio repetido entre HU paralelas: LIS-7472 tomó 5228/5230 y chocó con el login Google/Apple de LIS-7469, así que hubo que pasarlos a 5240/5242/5244 | Antes de elegir un número, `git fetch` y buscarlo en **todas** las ramas remotas: `for b in $(git branch -r); do git grep -n "= 5240;" $b -- '*Servicios*.java'; done`. Revisar `ServiciosMovil`, `ServiciosWebSite`, `ServiciosEnum` y `Servicios.php`. Tomar uno libre por encima del más alto en uso |
| Misma constante con distinto destino: `consultarEstadoDemo` en la app apuntaba a `cliente/consultar-estado-demo` (LIS-7473, `es_demo` booleano) y a `mis-pagos/consultar/estado-demo` (LIS-7472, `"S"`/`"N"` y fechas) | Al resolver el conflicto, no basta con "dejar ambos lados". Ver a qué endpoint y a qué DTO apunta cada consumidor. Si los formatos difieren, **renombrar la constante propia** (`consultarEstadoDemoMisPagos`) y actualizar a quienes la usan; nunca renombrar la de otro |
| Dos personas mergearon el sprint en la misma rama por separado y cada una resolvió distinto. Resultado: la app de un lado rompía Mis pagos y la del otro, la barra del demo | Una sola persona trae el sprint a la rama compartida. Antes de mergear: `git pull` de la rama. Después: avisar al compañero qué se renombró |
| El commit del merge salió incompleto: el renombre en `mis_pagos_repository_impl.dart` (sin conflicto, ` M`) se quedó sin agregar | Antes de cerrar el merge, `git status` debe tener solo `M `/`A ` en lo que se tocó. Todo archivo editado para resolver el merge va en el mismo commit. Después, correr `flutter analyze` o compilar sobre el commit, no solo sobre el árbol de trabajo |
| Un commit de otro quitó el control de permisos (403) de `frmMisPagos.php` | Al revisar la rama después de cambios ajenos, verificar que sigan los controles de seguridad propios. Patrón web: `$rcPermisosAccion` + `tienePermisoOpcion` al final del frm (LIS-7471) |

### Seguridad en ListoMovil
- Los datos del usuario se toman del token (`@AuthenticationPrincipal UserDetailsImpl`),
  **nunca** de un `{codigoUsuario}` en la ruta. Un endpoint con path variable permitía
  consultar a cualquier usuario y devolvía clave y token.
- El DTO de respuesta lleva solo los campos que usa la pantalla.
- `UsuarioServiceImpl.cargarUsuario` arma el principal de cada petición. Si se
  reconstruye con Lombok, copiar `id` y `email`: `instancia.builder()` llama al builder
  **estático** y devuelve uno vacío (NPE en `getId()`).

### Web vs app: el CF manda por canal
- La misma HU puede pedir cosas distintas en la web y en la app. Ejemplo: en el CF11 de
  LIS-7472 la tarjeta de la app no muestra los días restantes y la web sí.
- Una guía de pruebas pone el resultado esperado según el CF de **ese** canal, nunca
  copiado del otro.

### App Flutter: traducciones
- Toda clave nueva va en los tres `.arb` (`es_CO`, `en_US`, `pt_BR`), **traducida**.
  Ya pasó que el inglés y el portugués quedaron con el texto en español.
- Después de editar los `.arb`: `dart run intl_utils:generate` (`lib/generated` está
  en `.gitignore`, no se sube).
- Los textos de pantalla van por `S()`, nunca escritos directo en el widget.

### Pagos externos (TuCompra) desde la app
- Se pagan en el navegador externo (`launchUrl(..., LaunchMode.externalApplication)`),
  no en un WebView.
- ListoMovil expone una página puente pública que arma el formulario auto-submit. Solo
  acepta destinos https de `*.tucompra.com.co` / `*.tucompra.net` y escapa los valores
  con `HtmlUtils`.
- La confirmación de TuCompra (sonda) no llega a local. Para probar el refresco al volver
  a la app, simular el pago en la BD.

## 8. Checklist antes de pedir el PR

1. `git fetch` y probar el merge en seco contra la rama del sprint:
   `git merge-tree --write-tree HEAD origin/<sprint>` (código de salida 1 = conflicto).
2. Números de servicio sin repetir en las ramas remotas (sección 7).
3. **Limpieza de lo propio.** Quitar lo que **uno mismo** agregó en la HU y quedó sin uso
   por un cambio posterior:
   - imports;
   - constantes y valores de enum;
   - claves de traducción;
   - providers, métodos y DTOs;
   - archivos;
   - dependencias (`pom.xml`, `pubspec.yaml`).

   Ejemplos de la LIS-7472: se quitó Thymeleaf del `pom.xml`, se borró
   `PagoImplementacionService.dart` (el WebView) y se sacó el `new` del `show`.

   Cómo encontrarlo:
   - Revisar solo lo que está en `git diff origin/<sprint>...HEAD` y es de autoría
     propia (`git log -S"<símbolo>" --format='%h %an'`).
   - `flutter analyze <archivos de la HU>`.
   - Por cada constante o clave nueva, `grep` de sus usos.

   Lo que dejó otro compañero **no se toca**: se le reporta.
4. Revisar que no vayan archivos que no se suben: `Config.*`, `application.yml` con BD,
   puerto o clave, `target/`, `lib/generated`, `templates_c`, `.fvmrc`, `.vscode`, docs
   de análisis.
5. Compilar o analizar cada repo sobre el commit final:
   - Maven: `-q -o compile`;
   - app: `flutter analyze`.
