# Roadmap: Flutter & Dart — de 0 a experto 🚀

> Plan de aprendizaje para un dev backend senior (PHP / Laravel / **Magento**) que llega a
> mobile por primera vez. Ritmo objetivo **~1h/día**. Target **Android + iOS**, estado con
> **Riverpod**. Cada fase termina en un proyecto real dentro de su subcarpeta.

**Cómo usar este documento:** vamos fase por fase. No saltamos pasos. Cada concepto nuevo se
explica con una analogía a PHP/Laravel/Magento (ver la tabla **Rosetta** al final), se prueba en
código que corre, y se consolida en el proyecto de esa fase.

Leyenda de progreso: `⬜ pendiente` · `🟡 en curso` · `✅ hecho`

---

## Mapa de proyectos (subcarpetas)

| Carpeta | Proyecto | Lo que demuestras |
|---|---|---|
| `00-dart-basics/` | CLI en Dart puro | Dominas el **lenguaje** Dart sin la distracción de la UI |
| `01-ui-profile-card/` | Pantalla de perfil responsive | Composición de **widgets** y layout |
| `02-todo-app/` | To-Do con estado local + persistencia | Estado, formularios, navegación, `shared_preferences` |
| `03-weather-app/` | Clima consumiendo API REST | **Arquitectura por capas + Riverpod + http + go_router** |
| `04-shop-app/` | Mini e-commerce (tu zona Magento) | App completa: auth, DB local, carrito, offline |
| `05-shop-app` (testing) | Tests sobre la shop-app | **Unit + widget + integration tests**, coverage, mocks |
| `06-release-hardening/` | Endurecer y publicar la shop-app | **Seguridad OWASP**, performance, build release, CI/CD |
| `07-capstone/` | App final a tu elección | Todo integrado, calidad de producción |

---

## Fase 0 — Setup + Dart desde cero `⬜`
**Objetivo:** entorno mobile funcionando y soltura con el **lenguaje** Dart antes de tocar UI.
Tú ya programas; aquí lo que cambia es la *sintaxis y el sistema de tipos sano* respecto a PHP.

### 0.1 Entorno
- Confirmar `flutter doctor` (ya está ✓: Flutter 3.44, Android SDK 36, Linux, Chrome).
- **Dispositivo: celular físico real en espejo** (NO emulador). Activar *Opciones de desarrollador*
  + *Depuración USB* en el teléfono, conectarlo, verificar con `adb devices` / `flutter devices`,
  y espejar la pantalla con **`scrcpy`** (USB o WiFi) para ver la app mientras corre en el celular.
- Editor: VS Code + extensiones Dart/Flutter (o el que uses), `hot reload`.

### 0.2 Dart fundamentals (proyecto `00-dart-basics/`)
Lo enseñamos comparándolo punto por punto con PHP:
- Tipos, `var` / `final` / `const`, inferencia. **Null safety** (`?`, `!`, `late`) — el gran cambio vs PHP.
- Funciones, parámetros nombrados/opcionales, arrow functions.
- Colecciones (`List`, `Map`, `Set`) y sus métodos (`map`, `where`, `fold`…) ≈ Collections de Laravel.
- Clases: constructores, named constructors, `factory`, getters/setters, `this`.
- `enum`, **`sealed class`** y `records` (modernísimo, sin equivalente directo en PHP).
- **`async` / `await`, `Future`, `Stream`** — modelo asíncrono (en PHP casi todo es sync; aquí es central).
- **Pattern matching** y `switch` expression → *skill `dart-use-pattern-matching`*.

**Entregable:** una pequeña CLI en Dart (ej. gestor de tareas por terminal o parser de un JSON) usando
la *skill `dart-build-cli-app`*. Con esto ya "piensas en Dart".

---

## Fase 1 — Flutter UI: el modelo declarativo `⬜`
**Objetivo:** el cambio mental más grande. En Magento/Blade describes HTML y el estado vive aparte;
en Flutter **la UI es función del estado**: `UI = f(state)`. Todo es un **Widget**.

- Anatomía de una app Flutter, el **widget tree**, `BuildContext`.
- `StatelessWidget` vs `StatefulWidget` y el método `build`.
- **Composición sobre herencia** (analogía: componentes Blade / bloques de layout Magento, pero anidando widgets).
- Layout: `Row`, `Column`, `Stack`, `Container`, `Padding`, `Expanded`/`Flexible`.
- El modelo de **constraints** ("constraints go down, sizes go up") → *skill `flutter-fix-layout-issues`*
  para cuando aparezca el clásico `RenderFlex overflowed`.
- Diseño **responsive** (`LayoutBuilder`, `MediaQuery`) → *skill `flutter-build-responsive-layout`*.

**Entregable:** `01-ui-profile-card/` — una pantalla de perfil/landing rica y **responsive** (sin lógica aún).

---

## Fase 2 — Interacción y estado local `⬜`
**Objetivo:** hacer la UI viva. Primero con `setState` (y entender *por qué no escala*), formularios y navegación.

- `setState` y el ciclo de rebuild. Por qué levantar estado se vuelve doloroso → motiva Riverpod después.
- **Formularios** (`Form`, `TextFormField`, validación) — análogo a form requests/validación de Laravel.
- **Navegación** básica (`Navigator`, push/pop) y paso de datos entre pantallas.
- **Persistencia simple** con `shared_preferences` (≈ cache/clave-valor).

**Entregable:** `02-todo-app/` — app de tareas con CRUD en memoria + persistencia local. Tu primera app "de verdad".

---

## Fase 3 — Arquitectura + Riverpod + datos remotos `⬜`
**Objetivo:** el salto a profesional. Aquí entra todo lo que te resultará familiar de Laravel: capas,
inyección de dependencias y consumo de APIs — pero con el twist reactivo.

- **Arquitectura en capas** (UI / Logic / Data) → *skill `flutter-apply-architecture-best-practices`*.
  Analogía directa: Controller→Service→Repository de Laravel/Magento.
- **Riverpod a fondo:** `Provider`, `Notifier`/`AsyncNotifier`, `ref`, `watch`/`read`.
  Mentalo como el **service container + DI** de Laravel, pero *reactivo* (la UI se reconstruye sola).
- **HTTP** y consumo de API REST → *skill `flutter-use-http-package`*.
- **Serialización JSON** (de/ hacia models) → *skill `flutter-implement-json-serialization`*.
- **Routing declarativo** con `go_router` (deep links, rutas con params) → *skill `flutter-setup-declarative-routing`*.
- Manejo de estados async: loading / data / error de forma idiomática.

**Entregable:** `03-weather-app/` — app de clima que consume una API real, con capas, Riverpod, models
serializados y navegación con `go_router`.

---

## Fase 4 — App completa: mini e-commerce `⬜`
**Objetivo:** tu terreno. Construir una app con la complejidad de un comercio real — donde tu
experiencia Magento es oro (catálogo, carrito, cliente, checkout).

- **Autenticación** (login/registro) y manejo de sesión/token con `flutter_secure_storage`.
- **Base de datos local** (`sqflite` o `drift`) para catálogo/carrito offline-first.
- Estado de **carrito** global con Riverpod (analogía: el quote/cart de Magento).
- **Internacionalización** (es/en) → *skill `flutter-setup-localization`*.
- Buenas prácticas de UX: estados vacíos, loading, manejo de errores, optimistic updates.

**Entregable:** `04-shop-app/` — mini e-commerce: catálogo → detalle → carrito → checkout → auth.

---

## Fase 5 — Testing y calidad `⬜`
**Objetivo:** llevar la shop-app a calidad de equipo. Ya sabes testear en PHPUnit; aquí lo trasladamos.

- **Unit tests** de lógica/repos → *skills `dart-add-unit-test`, `flutter-tester`*.
- **Mocks** de dependencias (APIs, DB) con Mockito → *skill `dart-generate-test-mocks`*.
- **Widget tests** (renderizado e interacción) → *skill `flutter-add-widget-test`*.
- **Integration tests** (flujos completos) → *skill `flutter-add-integration-test`*.
- Patrón **Given-When-Then** y testing de **Riverpod providers** (vía `flutter-tester`).
- **Análisis estático** (`dart analyze`, `dart fix`) → *skill `dart-run-static-analysis`*.
- **Coverage** y reporte LCOV → *skill `dart-collect-coverage`*.

**Entregable:** suite de tests sobre `04-shop-app/` con coverage decente y CI local verde.

---

## Fase 6 — Seguridad, performance y release `⬜`
**Objetivo:** preparar para producción y publicación.

- **Auditoría de seguridad OWASP Mobile Top 10** → *skill `owasp-mobile-security-checker`*
  (secretos hardcodeados, storage inseguro, red, cripto…).
- **Performance:** rebuilds innecesarios, `const`, `widget_inspector`, profiling.
- **Widget previews** para iterar UI rápido → *skill `flutter-add-widget-preview`*.
- **Build release:** signing Android, flavors (dev/stg/prod), variables de entorno.
- **CI/CD** básico y notas de publicación a Play Store / App Store.

**Entregable:** `06-release-hardening/` — shop-app endurecida, auditada y con build release reproducible.

---

## Fase 7 — Capstone `⬜`
**Objetivo:** demostrar dominio. Una app a tu elección, de principio a fin, con todo lo aprendido y
calidad de producción (arquitectura, estado, tests, seguridad, release).

**Entregable:** `07-capstone/`.

---

## Apéndice — Tabla "Rosetta" (PHP/Laravel/Magento → Dart/Flutter)

| Tú ya conoces… | En Dart/Flutter es… | Nota |
|---|---|---|
| `composer.json` / Packagist | `pubspec.yaml` / pub.dev | Dependencias y metadatos |
| `composer install` | `flutter pub get` | Instalar dependencias |
| Namespaces / `use` | `library` / `import` | Organización de código |
| Clases, interfaces, traits | Clases, `abstract`, `mixin` | OOP familiar |
| Type hints (laxos) | Sistema de tipos **sano** + **null safety** | Aquí el compilador te protege de verdad |
| `null` por todos lados | `T?` explícito, `late`, `!` | El cambio mental clave del lenguaje |
| Promesas / colas async | `Future`, `async/await`, `Stream` | En PHP es excepción; aquí es el día a día |
| Collections de Laravel | métodos de `List`/`Iterable` (`map`, `where`…) | Casi 1:1 |
| Componentes Blade / layout XML Magento | **Widgets** (composición anidada) | Pero la UI es *función del estado* |
| Controller → Service → Repository | UI → Logic (Riverpod) → Data (Repository) | Misma idea de capas |
| Service container / DI de Laravel | **Riverpod providers** | DI **reactiva**: la UI reacciona al cambio |
| Rutas `routes/web.php` | `go_router` (rutas declarativas) | Soporta deep links y params |
| Eloquent models / `$model->toArray()` | models con `fromJson`/`toJson` | Serialización manual o generada |
| `php artisan migrate` / MySQL | `sqflite` / `drift` (SQLite local) | DB embebida en el dispositivo |
| `.env` + config | flavors + `--dart-define` | Entornos dev/stg/prod |
| PHPUnit | `package:test` + `flutter_test` | Unit / widget / integration |
| Mockery | Mockito (`build_runner`) | Generación de mocks |

---

### Notas de cada lección
Cada lección tiene su **manual HTML imprimible** en `NN-proyecto/notes/`, generado con la plantilla
de `templates/`. Pensados para imprimir y seguir en papel mientras programamos.

### Estado actual
- ✅ Entorno base: Flutter 3.44, Android SDK 36, MCP `dart-flutter`, 21 skills instaladas.
- ✅ Plantilla de notas HTML imprimibles en `templates/`.
- ✅ **Las 44 lecciones generadas** (manuales HTML en cada `NN-proyecto/notes/`).
- ✅ **Índice navegable** en `index.html` (raíz): progreso + notas por lección guardados en localStorage.
- 🟡 **Siguiente paso:** Fase 0 — abrir `index.html`, conectar el celular en espejo (`scrcpy`) y empezar L01 en `00-dart-basics/`.
