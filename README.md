# Agent Sanity Check — Console Simulator

Simulador de consola web de un health check de infraestructura cloud (`sanity_check.py`) con diagnóstico de IA y un agente conversacional para ejecutar acciones correctivas. Todo es simulado — demo para NiCE Sparkathon 2026 · AI First.

## Qué hace

1. Elige un escenario: **HEALTHY**, **DEGRADED** o **CRITICAL**.
2. **▶ RUN CHECK** ejecuta 9 chequeos (pods, logs, recursos, AWS, ELB, DB, endpoints, eventos K8s, SSM) que se imprimen línea a línea como en una terminal real.
3. Aparece el **AI DIAGNOSIS** con root cause, hipótesis rankeadas y next steps.
4. En **SUGGESTED ACTIONS** un agente conversacional propone acciones: puedes decirle `do it all`, pedir una específica (`restart pods`, `kill queries`, `investigate 5xx`), preguntar `why`, o `skip`. Entiende inglés y español.

## Cómo funciona

- App 100% estática: un solo `index.html` (Preact + HTM desde CDN). Sin backend, sin build, sin API keys.
- Los escenarios, chequeos y respuestas del agente son datos simulados incluidos en el código.

## Ejecutar localmente

```bash
python3 -m http.server 8080
```

Abrir http://localhost:8080

## Desplegar gratis

### Vercel

1. https://vercel.com → **Add New → Project → Import** `carbler/Agent-Sanity-Check`.
2. Framework Preset: **Other**, sin build command. **Deploy**.

### GitHub Pages

1. En el repo: **Settings → Pages** → Source: **Deploy from a branch** → `main` / root → **Save**.
2. Queda en `https://carbler.github.io/Agent-Sanity-Check/`.
