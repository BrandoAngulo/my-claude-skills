---
name: pruebas-pre-produccion
description: Orquesta una regresión funcional completa de un proyecto antes de subirlo a producción (o antes de un release grande) - fija el código a probar, arma el catálogo de casos desde la documentación y el código real, prepara el entorno local, despacha agentes probador-funcional por módulo, clasifica y corrige fallos, revisa lo no funcional (build, migraciones, variables, seguridad) y entrega un reporte go/no-go. Actívala SIEMPRE que Brando diga "haz las pruebas funcionales de todo", "que todo quede full para producción", "regresión completa", "vamos a salir a producción", "prueba todo antes del release" o pida probar varios módulos de punta a punta.
---

# Pruebas antes de producción

Objetivo: que al terminar Brando tenga **un reporte go/no-go con evidencia** y una lista corta de lo que solo él puede hacer. El orquestador (sesión principal) decide y revisa; los agentes prueban y corrigen.

## Reglas que no se negocian

- **Solo entorno local o de pruebas.** Nunca se ejecuta nada contra producción.
- **Contraseñas e inicio de sesión los pone Brando.** Ningún agente escribe contraseñas, tokens ni claves. Si un caso necesita sesión, se le pide a Brando que la inicie en el navegador integrado y se sigue con lo demás.
- **BD:** solo lectura, salvo las escrituras que el catálogo indique. Todo dato creado queda listado con su SQL de limpieza **sin ejecutar**.
- **Datos ficticios** para compradores y clientes.
- **Git:** solo lo que Brando autorizó en esta sesión. Las correcciones van en ramas `fix/<tema>/physics` (o la convención del proyecto) y nunca se mergean sin su orden.
- **Agentes:** los de `~/.claude/agents` (`probador-funcional`, `implementador`, `revisor`, `revisor-rapido`, `revisor-critico`); nunca un agente sin modelo. Consultar `selector-modelo` si hay dudas de costo.
- Toda decisión tomada sin Brando va a la **bitácora**: qué, por qué y qué cuesta si está mal.

## Pasos

### 1. Fijar qué código se prueba
- `git fetch` en cada repo. Anotar rama y HEAD de cada uno (normalmente `develop`).
- Confirmar que no hay ramas pendientes que deban entrar en la salida (`git branch -r --no-merged origin/develop`). Si hay, preguntar a Brando una sola vez.
- No cambiar de rama los checkouts de Brando sin avisar: si su checkout no está en la rama a probar o tiene cambios sin commitear, **pedírselo** o usar `git worktree`.

### 2. Armar el catálogo de casos
Carpeta: `<repo-de-contexto>/pruebas/<AAAA-MM-DD>-salida-produccion/`.

Fuentes, en este orden:
1. Reportes de pruebas anteriores (`pruebas/*.md`): reutilizar sus casos.
2. Planes y bitácoras de las features (`planes/`), y docs de pendientes del proyecto.
3. El código real: controllers y rutas del backend, páginas y rutas del front. Toda ruta o endpoint que exista y no tenga caso, se agrega.

`catalogo.md` es una tabla por módulo con: id, caso, tipo (API / UI / BD / visual), prioridad (**bloqueante** / alta / media), datos que usa, si requiere sesión y con qué rol, y el resultado esperado. Incluir siempre:
- el camino feliz de cada flujo que mueve dinero o inventario;
- los permisos (otro tenant → 404, rol sin permiso → 403, sin sesión → 401);
- la concurrencia y la idempotencia de lo que la tenga;
- los trabajos programados (vencimientos, limpiezas);
- la vista móvil de las pantallas principales.

### 3. Preparar el entorno (una sola petición a Brando)
Juntar en **un solo mensaje** todo lo que Brando debe hacer, por ejemplo:
- levantar el backend (lleva la contraseña de la BD) y el front;
- aplicar las migraciones pendientes en la BD local;
- iniciar sesión en el navegador integrado con cada usuario QA que el catálogo necesite;
- variables de entorno que falten (solo los nombres, nunca los valores).

Mientras tanto: verificar puertos y salud (`curl` a un endpoint público), y correr las suites automáticas de cada repo en modo silencioso para tener la línea base de fallos conocidos.

### 4. Ejecutar
- Un `probador-funcional` por módulo, con un brief en archivo: entorno, rama/HEAD, casos del catálogo, datos, ruta del reporte (`<modulo>.md`).
- **En serie** lo que comparte navegador o datos; en paralelo solo módulos de API pura con datos separados.
- Si un agente marca "requiere sesión", agrupar esos casos y pedirle a Brando la sesión una sola vez.

### 5. Clasificar y corregir fallos
Cada fallo es uno de:
- **bug** → brief con archivo:línea para `implementador` en una rama de corrección, `revisor` después (`revisor-critico` si toca dinero, permisos o concurrencia), y se re-prueban **solo** los casos fallidos;
- **dato o entorno** → se arregla el dato o se le pide a Brando; no es bug;
- **decisión de producto** → va a la lista de Brando, sin inventar la respuesta.

### 6. Revisar lo no funcional
- Builds de producción (`mvn -q package -DskipTests` o equivalente, `npm run build`).
- Migraciones: que todas las de las features estén en el script de despliegue y en orden.
- Variables de entorno de producción: lista de nombres requeridos frente a lo documentado.
- CORS, orígenes y URLs públicas configurables, no fijas en el código.
- Correo (SMTP), almacenamiento de archivos y trabajos programados configurados.
- Revisión rápida con la skill `app-security`: secretos en git, endpoints sin auth, buckets públicos.

### 7. Entregar
`<carpeta>/reporte-go-no-go.md`:
- **veredicto**: go / go con condiciones / no-go, y por qué;
- matriz por módulo con casos pasados, fallidos y no reproducibles, con enlace a cada reporte;
- bloqueantes abiertos;
- **lo que solo Brando puede hacer** (decisiones, credenciales, configuración de producción);
- datos creados y SQL de limpieza sin ejecutar;
- ramas de corrección creadas y su estado.

Respuesta final a Brando: veredicto, bloqueantes y su lista, en menos de 20 líneas.
