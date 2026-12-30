# BeOut Gym

App iOS para armar tus propias rutinas de gimnasio, entrenar marcando series y ver tu progreso. Misma cuenta y mismo Supabase que BeOut Block y BeOut Move.

Repo: [Be-Out/beout-gym](https://github.com/Be-Out/beout-gym). El detalle de cada cambio está en `app.md` del repo.

## Qué hace hoy

* **Rutinas propias**: ejercicios del catálogo o creados por vos, con series, repeticiones y descanso; plantillas para empezar rápido. Con "Distinto en cada serie" fijás repeticiones por serie (por ejemplo 12, 10 y 8) y el entrenamiento arranca con ese objetivo.
* **Plan semanal**: asignás una rutina a cada día. Inicio muestra "Hoy toca" según el plan y marca los días cumplidos. Se guarda en el dispositivo y en la nube (tabla `gym_weekly_plan`), y funciona sin conexión.
* **Entrenamiento**: peso y repeticiones por serie, descanso con cuenta regresiva, lo que levantaste la última vez y aviso de récord. Se puede **agregar un ejercicio**, **saltear** uno o **quitar una serie** sin tocar la rutina.
* **Progreso e historial**: gráficos por ejercicio, calendario de contribuciones compartido con Block y Move.

## Base de datos

Migraciones en `supabase/migrations/` y su reversión en `supabase/rollbacks/`.

* `0001_gym.sql`: ejercicios, rutinas, entrenamientos, series y contribuciones.
* `0002_gym_block_source.sql`: origen `block` en las contribuciones.
* `0003_gym_weekly_plan.sql`: plan semanal por usuario (0 = lunes … 6 = domingo), con RLS; al borrar una rutina sale sola del plan.
* `0004_gym_set_reps.sql`: columna opcional `set_reps` en `routine_exercises` con las repeticiones objetivo de cada serie; su largo tiene que coincidir con `target_sets`.

## Pendiente

* Probar con una cuenta real la sincronización del plan y que una rutina con objetivo por serie se guarde y se reabra igual.
