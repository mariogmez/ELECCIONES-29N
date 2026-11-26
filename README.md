# Modelo Electoral 29N · Simulación del Congreso (350 escaños)

Modelo estadístico desarrollado en **R** para estimar el reparto de escaños de las elecciones generales españolas del 29N y proyectar el escrutinio en tiempo real durante la noche electoral.

- **Web interactiva:** [modelo-electoral-29n.netlify.app](https://modelo-electoral-29n.netlify.app)

## Arquitectura del proyecto

1. **Agregador ponderado (*Poll of Polls*):** Combina los sondeos publicados hasta el cierre demoscópico ponderando por tamaño muestral ($\sqrt{N}$), decaimiento temporal exponencial y ajuste de *house effects*.
2. **Base territorial y oferta real:** Cruza 90.246 registros municipales de 2023 con las listas proclamadas en el BOE y la asignación de diputados por circunscripción.
3. **Simulación Monte Carlo:** Ejecuta 10.000 elecciones mediante distribución normal multivariante (`MASS::mvrnorm`) con matriz de covarianzas entre bloques, error provincial y aplicación exacta de la Ley D'Hondt (barrera del 3%).
4. **Motor de escrutinio en vivo:** Compara los municipios ya cerrados durante la noche electoral frente a su histórico de 2023 mediante suavizado bayesiano para neutralizar el sesgo rural inicial.

## Archivos principales

- `paso1_encuestas.R` — Ponderación demoscópica y estimación nacional.
- `modelo_preelectoral_v2.R` — Simulación Monte Carlo, matriz de covarianzas y cálculo D'Hondt.
- `escrutinio_vivo_29N.R` — Proyección bayesiana en tiempo real sobre avances municipales.
- `generar_web_29N.R` — Exportación de resultados a dashboard web interactivo.
