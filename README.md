<div align="center">

# Opciones sobre SPY: volatilidad implícita, griegas y straddle con cobertura delta

**Black-Scholes propio conectado a Interactive Brokers: volatilidad implícita ATM del 13 % a un mes, long straddle ATM de 23,83 $ con puntos muertos a −3,4 % y +3,5 % y comparación de la versión expuesta frente a la cubierta en delta**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![Estado](https://img.shields.io/badge/estado-entregado-2B6CB0)

Máster MIAX · Derivados · Enero 2026<br>
Óscar Romero Quincoces

[**Notebook final**](notebook_final.ipynb) · [Notebook base de clase](EJERCICIO_MIAX_2025.ipynb)

</div>

> **EN** — SPY options toolkit on top of Interactive Brokers (with a yfinance fallback): own Black-Scholes pricing, Greeks, implied volatility by bisection, smiles and surfaces.
> Builds a 30-day ATM long straddle ($23.83, break-evens at −3.4 % / +3.5 %), delta-hedges it daily with SPY and studies legging risk and SPY vs SPX.

---

<p align="center"><img src="images/straddle_payoff.png" width="90%" alt="Payoff del long straddle sobre SPY"></p>
<p align="center"><sub>Payoff al vencimiento del long straddle ATM (strike 695 $, SPY a 694,52 $): pérdida máxima igual a la prima y puntos muertos en 671,17 $ y 718,83 $.</sub></p>

## En una frase

> A partir del notebook de clase (conexión a IB, Black-Scholes, griegas y volatilidad implícita) se construye un
> **long straddle** sobre SPY, se cubre su delta cada día con el ETF, se compara el P&L **expuesto frente al
> cubierto**, se mide cuánto cuesta ejecutar las dos patas por separado (**riesgo de legging**) y se discute qué
> cambiaría con opciones sobre **SPX**.

## Resultados

Datos de mercado de IB (cuenta de *paper trading*, con datos diferidos cuando no hay suscripción) y precios
históricos de SPY. Cifras tomadas de las salidas de `notebook_final.ipynb`.

**Volatilidad implícita ATM** (vencimiento 13/02/2026, strike 695 $, T = 0,082 años)

| Método | IV call | IV put |
|---|---:|---:|
| Black-Scholes propio (bisección) | 12,96 % | 12,96 % |
| Modelo de Interactive Brokers (referencia) | 12,68 % | 12,60 % |

**Long straddle ATM a 30 días** (SPY a 694,52 $)

| Métrica | Valor |
|---|---:|
| Prima total (call 12,69 $ + put 11,14 $) | 23,83 $ |
| Puntos muertos | 671,17 $ / 718,83 $ |
| Delta / gamma | 0,059 / 0,0266 |
| Theta | −0,40 $/día |
| Vega | 1,58 $ por punto de volatilidad |

**Sensibilidad al strike:** el straddle ATM es el más barato (23,85 $) y el de rango de beneficio más estrecho
(47,71 $); con strikes al ±2 % la prima sube a 26,29–27,28 $ y la delta deja de ser neutral (−0,32 a +0,45).

**Riesgo de legging** (coste de entrada frente a la orden combo de 23,82 $)

| Escenario entre la primera y la segunda pata | Coste | Diferencia |
|---|---:|---:|
| SPY +0,5 % | 21,90 $ | −8,1 % |
| SPY −0,5 % | 25,11 $ | +5,4 % |
| IV +1 punto | 24,21 $ | +1,7 % |

<table>
<tr>
<td width="50%"><img src="images/pnl_analysis/legging_cost_impact.png" alt="Impacto del legging en el coste de entrada"><br><sub><b>Legging.</b> Coste total pagado en cada escenario frente a la orden combo (línea azul).</sub></td>
<td width="50%"><img src="images/pnl_analysis/delta_hedging_comparison.png" alt="Posición de cobertura en SPY y delta del straddle"><br><sub><b>Cobertura delta.</b> Acciones de SPY en cartera y delta del straddle en cada rebalanceo diario (dic. 2025 – ene. 2026).</sub></td>
</tr>
</table>

**Claves**

- La implementación propia de Black-Scholes reproduce la volatilidad implícita de IB con unas décimas de diferencia
  (12,96 % frente a 12,6–12,7 %) y griegas muy parecidas (delta de la call 0,542 frente a 0,536).
- El straddle es una apuesta a movimiento: necesita que SPY se mueva más de un 3,4–3,5 % antes del vencimiento y pierde
  unos 0,40 $ al día por theta.
- En el ejemplo histórico (20 sesiones hasta el vencimiento) el straddle expuesto pierde 23,52 $, casi toda la prima;
  la versión cubierta, con la contabilidad del notebook, acaba en −851,74 $. Esa contabilidad (incluido el flujo de
  caja de las acciones) da métricas poco coherentes, así que la comparación debe leerse con cautela.
- Ejecutar por patas puede abaratar o encarecer la entrada según hacia dónde se mueva el mercado: el riesgo es
  asimétrico y se evita con una orden combo.
- La neutralización de delta con calls OTM vendidas (sección 5) queda planteada pero, con los parámetros usados, el
  número de contratos redondea a cero y no modifica las griegas.

Proyecto académico: los análisis son ilustrativos y no constituyen una recomendación de inversión.

## Cómo funciona

```mermaid
flowchart LR
    A["Interactive Brokers<br/>(o yfinance)"] --> B["Cadenas de opciones<br/>SPY"]
    B --> C["Black-Scholes propio<br/>precio, griegas,<br/>IV por bisección"]
    C --> D["Smiles y superficie<br/>de volatilidad"]
    C --> E["Long straddle ATM<br/>payoff, sensibilidad"]
    E --> F["Cobertura delta diaria<br/>con SPY"]
    F --> G["P&L expuesto<br/>vs cubierto"]
    E --> H["Combo vs patas<br/>sueltas (legging)"]
```

1. **Base de clase (`EJERCICIO_MIAX_2025.ipynb`):** conexión a IB con `ib_insync`, contratos y cadenas de opciones de
   SPY, `bs_price`, `bs_greeks_manual`, `implied_vol_bisect`, smiles, superficie de volatilidad, evolución histórica
   de una opción y simulación de órdenes con cobertura.
2. **Straddle:** `construir_long_straddle` elige el strike ATM, valora call y put con Black-Scholes y calcula griegas y
   puntos muertos; se analiza la sensibilidad a strikes entre ATM−2 % y ATM+2 %.
3. **Cobertura delta:** `aplicar_delta_hedge` recalcula la delta cada día y compra o vende SPY para neutralizarla;
   las clases `LongStraddleStrategy` y `DeltaHedgedStraddleStrategy` hacen el *backtest* sobre datos simulados.
4. **P&L:** `calcular_pnl_sin_hedge` y `calcular_pnl_con_hedge` valoran la posición cada día y descomponen el P&L por
   griegas (aproximación de Taylor); `comparar_estrategias` resume métricas y escenarios.
5. **Ejecución:** `simular_ejecuciones` compara la orden combo con las patas sueltas en varios escenarios de precio y
   volatilidad.
6. **Reflexión SPY vs SPX:** tamaño del contrato, liquidación en efectivo, estilo europeo frente a americano,
   dividendos y fiscalidad.

## Reproducir

```bash
python -m venv venv
source venv/bin/activate        # en Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook_final.ipynb
```

- `notebook_final.ipynb` es autónomo y contiene toda la información final; puede cargar las funciones del notebook de
  clase o ejecutarse en el mismo kernel que `EJERCICIO_MIAX_2025.ipynb`.
- **Interactive Brokers (opcional):** TWS o IB Gateway con la API activada (*Enable ActiveX and Socket Clients*) y el
  puerto 7497 para *paper trading*. Sin IB, el notebook recurre a yfinance o a datos simulados.
- Los gráficos interactivos se guardan en `outputs/html/` y las figuras estáticas en `images/`.

## Estructura

```
derivatives-pricing/
├── notebook_final.ipynb               # notebook final: todos los objetivos y resultados
├── EJERCICIO_MIAX_2025.ipynb          # notebook base de clase (IB, Black-Scholes, griegas, IV)
├── tests/
│   ├── notebook_principal.ipynb       # versiones de trabajo del notebook
│   └── notebook_principal_yf.ipynb    # variante con datos de yfinance
├── images/                            # payoff, sensibilidad, cobertura con opciones
│   ├── greeks_evolution/              # evolución histórica de griegas
│   └── pnl_analysis/                  # P&L, cobertura, drawdown, legging
├── outputs/html/                      # gráficos interactivos (Plotly)
│   ├── volatility_smiles/
│   ├── volatility_surfaces/
│   ├── greeks/
│   ├── historical_analysis/
│   └── simulations/
├── requirements.txt
└── LICENSE
```

## Créditos y licencia

Óscar Romero Quincoces. El notebook `EJERCICIO_MIAX_2025.ipynb` es el código base del profesor del máster MIAX y se
conserva sin cambios. Licencia MIT.

<details>
<summary>Notas de la entrega</summary>

**Notebooks.** El proyecto se compone de dos notebooks principales: `EJERCICIO_MIAX_2025.ipynb`, el notebook del
profesor con la implementación base (conexión a Interactive Brokers, Black-Scholes, griegas y volatilidad implícita,
volatility smiles y surfaces), y `notebook_final.ipynb`, que contiene toda la información final: long straddle,
delta-hedging, backtesting, análisis de P&L histórico, simulación de ejecuciones (combo frente a patas sueltas),
riesgo de legging y reflexión técnica SPY frente a SPX.

**Objetivos del código original.**

1. Conexión a Interactive Brokers desde Python
2. Definir contratos de opciones sobre SPY y obtener cadenas
3. Estimación de volatilidad implícita (método de bisección)
4. Visualización de volatility smiles y surfaces
5. Cálculo de griegas (Delta, Gamma, Theta, Vega, Rho)

**Extensiones en `notebook_final.ipynb`.**

1. Análisis de sensibilidad del long straddle a diferentes strikes (ATM−2 % a ATM+2 %)
2. Backtesting de estrategias con la clase `LongStraddleStrategy`
3. Delta-hedging con la función `aplicar_delta_hedge` y la clase `DeltaHedgedStraddleStrategy`
4. Análisis de P&L con `calcular_pnl_sin_hedge` y `calcular_pnl_con_hedge`
5. Comparación estratégica entre straddle normal y delta-hedged
6. Simulación de ejecuciones (combo frente a patas sueltas) con análisis de riesgo de legging
7. Reflexión técnica sobre las diferencias entre SPY y SPX

**Principios de integración.**

1. **Preservar:** todo el código original se mantiene intacto.
2. **Reutilizar:** las funciones existentes se usan en lugar de reescribirlas.
3. **Extender:** las nuevas funcionalidades se añaden sin modificar las existentes.
4. **Consistencia:** se mantiene la nomenclatura original (`S`, `K`, `T`, `r`, `q`, `sigma`).
5. **Documentar:** cada sección nueva explica qué reutiliza del código original.

**Aprendizajes principales.**

- **Reutilización de código:** las funciones originales (`bs_price`, `bs_greeks_manual`) son robustas y garantizan
  coherencia.
- **Delta hedging:** transforma el straddle de apuesta direccional en apuesta pura sobre volatilidad.
- **Análisis de sensibilidad:** los straddles ATM ofrecen el mejor equilibrio entre coste y sensibilidad.
- **Backtesting:** la generación de datos de simulación permite validar estrategias sin datos históricos.
- **Descomposición de P&L:** el análisis por contribución de griegas permite entender qué factores pesan más en el
  resultado.

**Corrección respecto al README anterior.** Las carpetas `outputs/csv/` e `images/volatility_surfaces/` que se citaban
no existen en el repositorio; las superficies de volatilidad están en `outputs/html/volatility_surfaces/`.

</details>
