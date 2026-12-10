# DevQuest

> No solo escribas código. Entiéndelo. Mejóralo. Sube de nivel.

DevQuest es una plataforma de crecimiento profesional para desarrolladores impulsada por IA. Analiza repositorios reales de GitHub, detecta hallazgos de ingeniería respaldados por evidencia y los convierte en rutas de aprendizaje personalizadas y desafíos prácticos de programación (**Quests**), con un sistema de XP y progresión.

DevQuest **no** premia la cantidad de commits ni de líneas de código. Premia la mejora de la calidad, la mantenibilidad, la arquitectura, las pruebas, la documentación y las prácticas de ingeniería de tus proyectos.

> **Estado:** 🚧 En desarrollo. La aplicación está en construcción activa; este README se ampliará con instrucciones completas de instalación, despliegue y resultados de pruebas a medida que avancen las funcionalidades.

---

## Vista previa

> Capturas de la aplicación en desarrollo ejecutándose en **modo demo** (datos de ejemplo ficticios, claramente identificados en la interfaz).

**Dashboard** — progresión, resumen de ingeniería por dimensión y el indicador "Not enough data" cuando falta evidencia.

![Dashboard de DevQuest](docs/screenshots/dashboard.png)

**Reporte de análisis** — puntaje general, confianza por dimensión, verificaciones evaluadas y no disponibles, hallazgos con evidencia, recomendaciones de IA y quests personalizadas ([captura de página completa](docs/screenshots/analysis-report-full.png)).

![Reporte de análisis de DevQuest](docs/screenshots/analysis-report.png)

**Quests** — desafíos generados a partir de hallazgos reales, con dificultad, recompensa de XP y estado.

![Quests de DevQuest](docs/screenshots/quests.png)

## Qué preguntas responde

1. ¿Qué estoy haciendo bien como desarrollador?
2. ¿Qué debilidades técnicas debería mejorar?
3. ¿Qué acciones concretas puedo tomar para ser mejor?

## Funcionalidades principales

- **Análisis de repositorios** — obtiene datos reales del repositorio (metadatos, árbol de archivos, archivos fuente relevantes, README, commits) mediante la API REST de GitHub.
- **Análisis estático determinista** en seis dimensiones:
  | Dimensión | Peso por defecto |
  |---|---|
  | Calidad de código | 25% |
  | Arquitectura | 20% |
  | Pruebas | 20% |
  | Indicadores de seguridad | 15% |
  | Documentación | 10% |
  | Prácticas de Git | 10% |
- **Interpretación con IA** — un LLM (solo del lado del servidor) explica los hallazgos *reales* y sugiere mejoras y temas de estudio. El resultado de la IA siempre está identificado y se distingue de los resultados del análisis estático.
- **Puntaje transparente** — cada dimensión informa puntaje, confianza, verificaciones evaluadas, verificaciones no disponibles y una explicación. La falta de evidencia se muestra como *Not enough data*, nunca como un fallo.
- **Quests** — desafíos generados a partir de hallazgos reales, con instrucciones, criterios de aceptación, dificultad y recompensas de XP. Una quest completada se marca como *autodeclarada* (*Self-reported*) salvo que se verifique realmente.
- **Progresión** — XP, niveles, logros e historial de transacciones de XP, otorgados siempre del lado del servidor con garantías de idempotencia.
- **Perfil de habilidades y rutas de aprendizaje** — distingue tecnologías detectadas, prácticas observadas, habilidades demostradas y habilidades autodeclaradas.
- **Historial y comparación** — compara análisis compatibles del mismo repositorio para ver hallazgos resueltos, nuevos y pendientes.
- **Modo demo** — un modo claramente identificado, con datos de ejemplo ficticios, que funciona sin ninguna credencial.

## Principios del producto

- Datos reales por encima de métricas inventadas.
- Análisis basado en evidencia por encima de opiniones de IA sin respaldo.
- Recomendaciones accionables por encima de consejos genéricos.
- Crecimiento del desarrollador por encima de la gamificación vacía.
- Puntajes transparentes por encima de calificaciones arbitrarias.
- Privacidad y seguridad por defecto.

El puntaje evalúa el **repositorio** analizado, no el valor ni la competencia general de su autor.

## Stack tecnológico

**Frontend:** React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router · TanStack Query · Zustand · React Hook Form · Zod · Lucide

**Backend:** Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions sobre Deno)

**Integraciones:** API REST de GitHub · GitHub OAuth · Proveedor de LLM (Anthropic u OpenAI, del lado del servidor)

**Despliegue:** Vercel (frontend) · Supabase (backend)

## Arquitectura

```
src/
  app/          # providers, router, layouts, guards de rutas
  features/     # módulos por funcionalidad (auth, dashboard, repositories,
                # analysis, quests, skills, achievements, history, ...)
  shared/       # ui (design system), lib (clientes/utilidades), tipos de dominio, datos demo
supabase/
  migrations/   # esquema, políticas RLS, funciones RPC, datos de configuración
  functions/
    _shared/    # motor de análisis sin dependencias de framework, cliente de GitHub, scoring, LLM, quests
    analyze-repository/
    github-proxy/
docs/           # especificación, contratos y documentación de base de datos y del motor de análisis
```

### Pipeline de análisis

```
metadatos → árbol de archivos → selección de archivos relevantes → análisis estático → extracción de evidencia
        → interpretación con IA → scoring → recomendaciones → generación de quests → persistencia
```

Las reglas deterministas producen hallazgos medibles (con rutas de archivo y rangos de líneas); el LLM solo interpreta la evidencia que recibe. Los secretos detectados en archivos fuente se ocultan de inmediato y nunca se almacenan, registran ni envían al LLM.

### Modelo de seguridad

- Row Level Security en todas las tablas con datos de usuario.
- La asignación de XP, la finalización de quests y el desbloqueo de logros ocurren únicamente en funciones de base de datos `SECURITY DEFINER` con claves de idempotencia: los clientes no pueden asignarse XP a sí mismos.
- Los tokens de GitHub, las claves del LLM y la service-role key de Supabase solo se usan del lado del servidor.

## Primeros pasos

> Las instrucciones completas se finalizarán cuando termine la implementación.

```bash
pnpm install
cp .env.example .env.local   # completa VITE_SUPABASE_URL y VITE_SUPABASE_ANON_KEY
pnpm dev
```

Sin credenciales de Supabase la aplicación igual funciona y ofrece el **modo demo** identificado como tal.

### Variables de entorno

| Variable | Dónde | Necesaria para |
|---|---|---|
| `VITE_SUPABASE_URL` | frontend | autenticación y datos (obligatoria fuera del modo demo) |
| `VITE_SUPABASE_ANON_KEY` | frontend | autenticación y datos (obligatoria fuera del modo demo) |
| `GITHUB_TOKEN` | secret de Edge Functions | límites más altos de la API de GitHub (opcional) |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | proveedor de Supabase Auth | inicio de sesión con GitHub OAuth (opcional) |
| `LLM_PROVIDER` / `LLM_API_KEY` / `LLM_MODEL` | secret de Edge Functions | interpretación con IA (opcional; el análisis se completa igual sin ella) |

### Supabase

```bash
pnpm exec supabase login
pnpm db:link --project-ref <tu-project-ref>
pnpm db:push               # aplica las migraciones
pnpm functions:deploy      # despliega las edge functions
```

## Documentación

| Documento | Contenido |
|---|---|
| [Especificación del producto](docs/SPEC.md) | Visión del producto, principios, funcionalidades, scoring, sistema de quests y criterios de aceptación |
| [Contratos compartidos](docs/CONTRACTS.md) | Decisiones técnicas vinculantes: estructura, enums de la base de datos, RPCs, APIs de las edge functions, formato de errores, tokens de diseño |
| [Base de datos](docs/DATABASE.md) | Esquema, matriz de RLS, firmas de RPC y formatos de respuesta |
| [Motor de análisis](docs/ANALYSIS_ENGINE.md) | Pipeline, catálogo de reglas, fórmula de scoring, contrato con el LLM |

> Los documentos técnicos de `docs/` están en inglés.

## Hoja de ruta

- [x] Especificación del producto y contratos compartidos
- [x] Esquema de base de datos, políticas RLS y funciones RPC
- [x] Base del frontend y design system
- [x] Motor de análisis y Edge Functions
- [ ] Páginas de funcionalidades (dashboard, repositorios, reportes, quests, habilidades, historial, configuración)
- [ ] Despliegue (Vercel + Supabase)
- [ ] Pruebas automatizadas

## Licencia

Por definir.
