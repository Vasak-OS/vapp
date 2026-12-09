# vapp — plantilla de aplicaciones de VasakOS

Punto de partida para una aplicación del escritorio de VasakOS. Se clona, se
renombra y se escribe la aplicación encima: la ventana, el idioma de la sesión,
el tema, el menú contextual y el empaquetado ya vienen resueltos.

## Tecnología

- **Tauri 2** con backend en **Rust** (edición 2021) y frontend en **Vue 3 +
  TypeScript**.
- **Vite** como servidor de desarrollo y empaquetador, con **Tailwind CSS 4**.
- **bun** como gestor de paquetes y ejecutor de pruebas.
- Plugins de escritorio ya conectados: `vicons`, `config-manager`, `i18n`,
  `vsk-contextual-menu`, `vsk-journal` y `shell`.

## Estado

[![CI](https://github.com/Vasak-OS/vapp/actions/workflows/ci.yml/badge.svg)](https://github.com/Vasak-OS/vapp/actions/workflows/ci.yml)
[![Licencia](https://img.shields.io/github/license/Vasak-OS/vapp?style=flat)](LICENSE)
[![Cobertura](https://sonarcloud.io/api/project_badges/measure?project=Vasak-OS_vapp&metric=coverage&style=flat)](https://sonarcloud.io/summary/new_code?id=Vasak-OS_vapp)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Vasak-OS_vapp&metric=alert_status&style=flat)](https://sonarcloud.io/summary/new_code?id=Vasak-OS_vapp)
[![Tamaño repo](https://img.shields.io/github/repo-size/Vasak-OS/vapp?style=flat)](https://github.com/Vasak-OS/vapp)

## Requisitos

- **bun**: el repositorio usa `bun.lock`, `bunfig.toml` y `bunx --bun` en todos
  sus scripts. No fija una versión mínima.
- **Rust estable con `cargo`**, edición 2021. El repositorio no trae
  `rust-toolchain.toml` ni fija versión de Rust.
- **Linux** con las bibliotecas de desarrollo que pide la compilación de Rust,
  tal como las instala el CI (`.github/workflows/ci.yml`, `paquetes_rust`):
  `libwebkit2gtk-4.1-dev`, `lld` y `build-essential`.
- Las dependencias de ejecución del paquete `.deb` están en
  `src-tauri/tauri.conf.json` → `bundle.linux.deb.depends`.

## Comandos

Scripts de `package.json`:

| Comando | Qué hace |
| --- | --- |
| `bun install` | Instala las dependencias. |
| `bun run dev` | Levanta Vite en el puerto 1420. |
| `bun run build` | Chequeo de tipos (`vue-tsc --noEmit`) y build de Vite. |
| `bun run preview` | Sirve el build de Vite. |
| `bun run tauri dev` | Abre la aplicación contra el servidor de desarrollo. |
| `bun run tauri build` | Empaqueta la aplicación (el `.deb`, según `tauri.conf.json`). |
| `bun run lint` | `biome check .` sobre `src/`. |
| `bun run lint:fix` | Igual que `lint`, corrigiendo lo que se pueda. |
| `bun run format` | `biome format --write .`. |
| `bun test` | Corren las pruebas del frontend. |

Comandos de Cargo:

| Comando | Qué hace |
| --- | --- |
| `cargo test --manifest-path src-tauri/Cargo.toml` | Corre las pruebas del backend. |
| `cargo build --manifest-path src-tauri/Cargo.toml` | Compila el backend. |

`bun run build` sólo compila el frontend. La aplicación completa —frontend,
backend y paquete— sale de `bun run tauri build`.

## Estructura

```
index.html                     entrada del frontend
vite.config.ts                 Vite en el puerto 1420
biome.json                     lint y formato del frontend
bunfig.toml                    precarga de las pruebas
src/
  main.ts                      plugins, CSP e i18n del frontend
  App.vue                      carga de configuración y tema
  assets/main.css              Tailwind, tokens de la librería y variables del tema
  layouts/WindowAppLayout.vue  marco de la ventana
  tools/
    csp.ts                     saneado de las URLs de violaciones de CSP
    interpolar.ts              interpolación de textos traducidos
    theme-cache.ts             recuerda el tema entre arranques
tests/                         pruebas del frontend (bun test)
src-tauri/
  src/main.rs                  llamada a la librería
  src/lib.rs                   registro de plugins
  src/locales.rs               idioma de la sesión y ruta de los catálogos
  locales/{es,en}.yml          los textos
  tests/locales.rs             validación de los catálogos
  capabilities/default.json    permisos de la ventana
  tauri.conf.json              ventana, CSP y empaquetado
.github/workflows/ci.yml       llama al CI compartido de la organización
```

## Lo que ya viene resuelto

Cada pieza está en la plantilla porque su ausencia rompía algo en las
aplicaciones reales. El código de cada archivo explica el porqué.

- **Ventana sin decoración con barra propia**: `WindowAppLayout.vue` recibe el
  contenido en un `slot` y la capability `default.json` habilita arrastrar,
  maximizar, minimizar y cerrar.
- **Idioma de la sesión**: `src-tauri/src/locales.rs` resuelve el idioma y la
  ruta de los catálogos; los textos viven en `locales/{es,en}.yml`.
- **Textos traducidos**: `t()` no interpola, por eso existe
  `src/tools/interpolar.ts`.
- **Política de contenido**: la CSP está en `tauri.conf.json` y `src/tools/csp.ts`
  sanea las URLs que se registran al bloquearse un recurso.
- **Menú contextual del escritorio**: `src/main.ts` lo conecta con el plugin
  `vsk-contextual-menu`.
- **Tema sin parpadeo**: `src/tools/theme-cache.ts` guarda el tema y
  `index.html` lo reaplica antes de montar Vue.
- **Guardia de diseño**: `tests/design-guard.test.ts` comprueba que las clases
  y los tokens que se usan existan en la librería.

### Iconos

Los iconos salen de `ThemeIcon` de `@vasakgroup/vue-libvasak`, siempre por
**nombre** y nunca por ruta, porque el pack del tema cambia en caliente:

```vue
<ThemeIcon name="view-refresh" type="symbol" :size="16" />
```

`type` elige la variante (`icon` o `symbol`) y `alt` se pasa sólo cuando el
icono es la etiqueta.

## Crear una aplicación nueva

```bash
git clone https://github.com/Vasak-OS/vapp mi-app
cd mi-app
rm -rf .git
git init
bun install
```

Después hay que renombrar la plantilla en estos lugares:

| Archivo | Qué cambiar |
| --- | --- |
| `package.json` | `name` |
| `src-tauri/Cargo.toml` | `name`, `[lib] name` (`mi_app_lib`) y `description` |
| `src-tauri/tauri.conf.json` | `productName`, `identifier` (`ar.net.vasak.mi-app`) y `app.windows[0].title` |
| `index.html` | `<title>` |
| `src-tauri/src/main.rs` | `vapp_lib::run()` → `mi_app_lib::run()` |
| `.github/workflows/ci.yml` | `pruebas_rust: -p vapp` → `-p mi_app` |

El `identifier` decide dónde van la configuración y los datos de la aplicación:
cambiarlo después de la primera ejecución deja huérfano lo que ya se guardó. El
nombre del crate tiene que coincidir con el de `pruebas_rust` o las pruebas de
Rust del CI no encuentran el paquete. Al cambiar el nombre, `Cargo.lock` y
`bun.lock` se regeneran solos en la siguiente compilación o instalación.

Verificá que todo siga verde antes de escribir código:

```bash
bun test
cargo test --manifest-path src-tauri/Cargo.toml
```

## Pruebas

Las pruebas del frontend corren con `bun test`; `bunfig.toml` precarga
`tests/preparar.ts` para que el DOM y los dobles de Tauri estén puestos antes de
importar un componente. Cubren, entre otras cosas, la interpolación de textos,
el saneado de las URLs de CSP, la caché del tema, la guardia de diseño, las
dependencias del `.deb` y el marco de la ventana.

Las pruebas del backend están en `src-tauri/tests/locales.rs` y validan los
catálogos de idioma. El CI las corre porque `.github/workflows/ci.yml` declara
`pruebas_rust: -p vapp`.

## Contribuir

- **Seguridad:** [SECURITY.md](https://github.com/Vasak-OS/.github/blob/main/SECURITY.md)
- **Aviso de seguridad:** [AVISOS.md](https://github.com/Vasak-OS/.github/blob/main/AVISOS.md)
- **Modelo de amenazas:** [THREAT-MODEL.md](https://github.com/Vasak-OS/.github/blob/main/THREAT-MODEL.md)
- **Plantillas de issue:** [.github/ISSUE_TEMPLATE](https://github.com/Vasak-OS/.github/tree/main/.github/ISSUE_TEMPLATE)
- **Reglas del taller:** [AGENTS.md](https://github.com/Vasak-OS/workspace/blob/main/AGENTS.md)

## Contribuidores

[Ver todos los contribuidores](https://github.com/Vasak-OS/vapp/graphs/contributors)

## Donadores / Sponsors

[![Sponsors](https://img.shields.io/github/sponsors/Vasak-OS?style=flat&label=Sponsors)](https://github.com/sponsors/Vasak-OS)

[💖 Donar al proyecto](https://github.com/sponsors/Vasak-OS) ·
[Dona por otros medios](https://os.vasak.net.ar/donate/)

## Licencia

`GPL-3.0` — ver [LICENSE](LICENSE).
