# Agente de IA

Repo: [Be-Out/ia_beout](https://github.com/Be-Out/ia_beout). Es un proyecto de Claude Code que trabaja sobre las apps BeOut (Block, Move y Gym), la landing y esta documentación. Las instrucciones viven en su `CLAUDE.md`.

## Qué hace

Lee y edita el código Swift, gestiona issues de GitHub, consulta Supabase (solo lectura) y se apoya en la documentación oficial de Apple antes de usar una API.

## MCPs

* **supabase**: proyecto compartido por las tres apps, en modo solo lectura.
* **github**: issues y PRs de los repos BeOut (requiere `GITHUB_PAT`).
* **apple-docs**: documentación de Apple; se consulta siempre antes de escribir código.
* **xcode**: builds, previews y crashes. Solo funciona en Mac.

## Skills

| Skill | Para qué |
|---|---|
| `swift-feature` | Flujo para implementar una feature o fix. |
| `github-issues` | Buscar, crear, comentar y cerrar issues. |
| `supabase-db` | Consultar esquema y crear migraciones (siempre con aprobación). |
| `create-pr` | Abrir un PR con checklist de testing. |
| `debug` | Diagnosticar crashes, builds, datos y UI. |
| `build-remoto` | Compilar y sacar capturas en una Mac remota por SSH. |

## Trabajar desde Linux o Windows

Compilar iOS exige Xcode, que solo existe en macOS. Sin Mac local, el agente usa `build-remoto`:

1. Sincroniza el repo a una Mac por SSH (`rsync`, sin `.git`).
2. Compila con `xcodebuild` sin firma, eligiendo el simulador por ID.
3. Instala y lanza la app con `simctl`, y saca capturas con `simctl io screenshot`.
4. Corre los tests con `xcodebuild test`.

Los datos de la Mac (host, usuario, carpeta) van en `.claude/repos.config`, que no se versiona. Requisitos en la Mac: SSH activo, la clave pública autorizada y Xcode con los componentes instalados (`sudo xcodebuild -runFirstLaunch` la primera vez). Para navegar pantallas sin cuenta se usan los argumentos de debug de [Pantallas de Move](../beout-move/pantallas.md).

## Repos que conoce

Block, Move, Gym, landing, `beout-docs` (documentación técnica) y [`beout-ayuda`](https://github.com/Be-Out/beout-ayuda) (ayuda para usuarios finales, MkDocs con tema Read the Docs, en `ayuda.beoutlife.com`).

## Reglas clave

* Nunca se modifica la base de datos sin un plan y un "sí" explícito del usuario.
* Nunca se hace push a `main` sin preguntar.
* Cada feature importante se anota en el `app.md` del repo y se propone actualizar esta documentación.
