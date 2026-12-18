# GOAL.md — Proyecto 10: Ecuaciones de Euler-Lagrange (Mecánica Analítica)

## 1. Meta Principal
Sintetizar, demostrar formalmente, ilustrar gráficamente de forma agnóstica y validar computacionalmente las Ecuaciones de Euler-Lagrange desde el principio variacional de Hamilton hasta sistemas dinámicos paramétricos (conservativos y con fuerzas generalizadas / restricciones holonómicas).

La entrega final será un dossier técnico autocontenido en LuaLaTeX (`main.pdf`) con diagrama vectorial `standalone` en `figures/tikz/` y scripts verificables en Python y MATLAB embebidos bajo ISO 32000-1.

## 2. Criterios de Éxito
- **Métrica 1:** `KnowledgeBase/` poblado con fuentes primarias de mecánica analítica (Goldstein, Landau-Lifshitz, Arnold) y estándares TikZ/PGF.
- **Métrica 2:** Figura maestra vectorial en `figures/tikz/` compilable en `standalone`, 100% agnóstica, sin colisiones y con capas PGF aisladas.
- **Métrica 3:** Agnosticismo paramétrico absoluto en ecuaciones y diagrama (coordenadas generalizadas $q_i$, $\dot{q}_i$, $L$, acción $S$, variación $\eta_i(t)$).
- **Métrica 4:** Scripts ejecutables en `simulations/python/` (SymPy/SciPy) y `simulations/matlab/` validando la equivalencia variacional-newtoniana bajo múltiples conjuntos de parámetros.
- **Métrica 5:** Compilación limpia en LuaLaTeX (`main.pdf`) con artefactos embebidos ISO 32000-1 y aprobación HITL bajo BRÚJULA v4.0.