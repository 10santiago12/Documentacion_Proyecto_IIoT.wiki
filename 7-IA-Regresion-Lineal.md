# 7. IA: regresión lineal carrera → volumen

## 7.1 Por qué

Sin celda de carga, el PLC debe estimar el volumen entregado a partir de la **carrera del émbolo**, que en este banco es el barrido fijo del motor (`Cfg_CarreraMotor_mm`). El modelo geométrico ideal es `V = π·d²·x/4`, pero las holguras, el aire y el goteo lo alejan de la realidad. Se aprende la relación real con datos medidos con una **balanza externa**.

## 7.2 Modelo

`volumen [mL] = A · carrera [mm] + B`

* **Sin datos (< 3 muestras):** modelo ideal, `A = π·d²/4/1000`, `B = 0`, con `d = Cfg_DInt_mm`.
* **Con ≥ 3 muestras:** mínimos cuadrados. Se calculan también R² y RMSE.
* La dosis entregada se estima como `V = A·x + B` con la carrera del motor; si `x ≤ 0` o `x > Cfg_CarreraMax_mm`, el ciclo no inicia. Con una carrera fija las muestras de calibración se agrupan y el ajuste puede volver al modelo ideal; variar la carrera requiere cambiar el barrido del motor en el firmware.
* Si el ajuste da una pendiente absurda (`A ≤ 0,001`), se descarta y se vuelve al modelo ideal.
* Se guardan hasta 30 muestras (FIFO), retentivas.

## 7.3 Cómo se alimenta

Tras dosificar, el operador pesa el tubo, ingresa la masa en el HMI y pulsa **REGISTRAR MASA**: `V_medido = masa / 0,998 g/mL`, se calcula el error contra la consigna y el resultado pasa a **ACEPTADO** (|error| ≤ 5 %) o **RECHAZADO**, y la pareja (carrera, volumen) entra a la regresión. **BORRAR CAL.** limpia las muestras.

## 7.4 Pseudocódigo

```text
al registrar masa(m):
    v ← m / densidad
    error% ← (v − dosis_set) / dosis_set · 100
    resultado ← ACEPTADO si |error%| ≤ tol sino RECHAZADO
    agregar (carrera, v) a la tabla (descartar la más antigua si hay 30)

ajustar():
    A, B ← modelo ideal
    si n ≥ 3:
        den ← n·Σx² − (Σx)²
        si |den| > ε:
            A ← (n·Σxy − Σx·Σy) / den
            B ← (Σy − A·Σx) / n
            R² ← 1 − SSres / SStot ; RMSE ← √(SSres / n)
            si A ≤ 0,001: volver al modelo ideal
```

## 7.5 Qué se puede y qué no afirmar

* Es una función de ML **simple**; no hay evidencia de mejora hasta tener datos reales y comparar el error con y sin corrección, separando datos de calibración y de evaluación.
* Sin sensor de dosis, una dosis **no se puede confirmar** automáticamente: el resultado por defecto es **NO VERIFICADO (estimado)**. **No se afirma control por masa ni error ≤ 5 %** hasta medirlo.
