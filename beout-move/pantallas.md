# Pantallas

Navegación principal: `TabView` en `RootView.swift` con tres pestañas (`AppState.selectedTab`): **Inicio** (0), **Amigos** (1) y **Perfil** (2). Antes del `TabView` hay splash, login (`AuthView`) y onboarding (`OnboardingView`).

## Inicio

`Presentation/Home/HomeView.swift`

* Hero card con los pasos de hoy, barra de progreso hacia el objetivo y subtítulo según el avance.
* Tarjetas: racha actual (con ícono de día libre), mejor racha, distancia, calorías y objetivo diario.
* Sugerencia de objetivo diario cuando el usuario camina más que su meta.
* Compartir con foto: `PhotoShareFlow` y `PhotoOverlayCard`.
* Tarjeta del ecosistema BeOut (`BeOutEcosystemCard`) con accesos a BeOut Block y BeOut Gym (`beout://`, `beoutgym://`).

## Amigos

`Presentation/Friends/`

* Búsqueda y alta de amigos por nombre o email.
* Desafíos 1 contra 1 con progreso y fecha de cierre.
* Ranking semanal con liga (por ejemplo Oro, con pasos faltantes para la siguiente).
* Feed de actividad, detalle de cada amigo y envío de reacciones (`ShareWithFriendSheet`).

## Recorridos

`Presentation/Routes/`: seguimiento en vivo (`RouteTrackingView`), resumen con parciales por km (`RouteSummaryView`), historial y tarjeta para compartir.

## Perfil

`Presentation/Profile/ProfileView.swift`: datos de la cuenta y foto, estadísticas (mejor racha, días cumplidos, mejor día, promedio, día más activo, mejor semana, pasos totales), logros, unidades, idioma, recordatorios y eliminar cuenta.

## Ver las pantallas sin cuenta (solo debug)

En builds de debug hay argumentos de lanzamiento para probar sin Supabase ni HealthKit real:

| Argumento | Efecto |
|---|---|
| `-sampleData` | Entra directo a la app (sin login ni onboarding) con pasos, amigos, desafíos y ranking de ejemplo. |
| `-tab N` | Abre la pestaña `N` (0 Inicio, 1 Amigos, 2 Perfil). |
| `-showAuth` | Muestra el login aunque haya sesión. |

En release estos argumentos no hacen nada. Ejemplo en el simulador:

```bash
xcrun simctl launch UDID BeOut.beoutmove -sampleData -tab 1
```

Para compilar y sacar capturas sin Xcode local, ver [Agente de IA](../agente/index.md).
