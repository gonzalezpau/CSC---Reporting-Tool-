# 🎨 QUICK REFERENCE - Insights Avanzados

## Una Página de Referencia Rápida

---

## 🎯 Acceso

```
Panel Oficial Csc.html → Botón sidebar "📊 Insights" → Sección abierta
```

---

## 📊 Los 4 Componentes

### 1. KPI SUMMARY (Arriba)
```
┌──────────────┬──────────────┬──────────────┐
│ Total Casos  │ Clientes     │ Días datos   │
│   350        │    12        │   45         │
└──────────────┴──────────────┴──────────────┘
```
**Uso**: Vista rápida de métricas principales

---

### 2. TOP CLIENTES
```
🏥 Cliente A     150 casos  ▓▓▓▓▓▓░░░  43%
🏥 Cliente B     120 casos  ▓▓▓▓░░░░░  34%
🏥 Cliente C      60 casos  ▓▓░░░░░░░  17%
```
**Uso**: Identificar VIPs, concentración

---

### 3. ANOMALÍAS
```
📈 PICO CRÍTICA    - Ene 23 (250 vs 100)
📉 CAÍDA MEDIA     - Ene 15 (30 vs 100)
```
**Uso**: Detectar problemas automáticamente

---

### 4. GRÁFICOS
```
Distribución por Cola        Distribución por Equipo
SES  ████████░  43%         HUM  40%
SPT  ██████░░░  34%         URI  35%
L1   ███░░░░░░  17%         OSNA 20%
L2   ░░░░░░░░░   6%         OTROS 5%
```
**Uso**: Entender carga de trabajo

---

## 🎨 COLORES

| Elemento | Color | Código |
|----------|-------|--------|
| Primario | Azul | #1f8ac0 |
| Verde | Verde | #4db27a |
| Alerta | Naranja | #f97316 |
| Crítico | Rojo | #ef4444 |

---

## 🔄 FLUJO DE ACTUALIZACIÓN

```
Cambio de Filtro
    ↓
updateAll()
    ↓
updateInsights()
    ↓
├→ renderTopClients()
├→ renderAnomalies()
├→ renderInsightCharts()
└→ updateInsightKPIs()
    ↓
Dashboard Actualizado
```

---

## 📱 RESPONSIVE

| Pantalla | Layout |
|----------|--------|
| Móvil | 1 card por fila |
| Tablet | 2-3 cards por fila |
| Desktop | 3+ cards + gráficos |

---

## 🧮 CÁLCULOS

### Top Clientes
```
1. Contar casos por cliente
2. Ordenar descendente
3. Tomar top 5
```

### Anomalías
```
mean = Σ casos / n días
σ = desv estándar
anomalía si: |casos - mean| > 1.5σ
```

### Único Clientes
```
Set de clientes distintos
(ignora nulls y "Sin Cliente")
```

### Días Datos
```
Set de fechas únicas
(2025-01-23, 2025-01-24, ...)
```

---

## 🎯 SEVERIDAD ANOMALÍAS

| Cambio | Severidad | Ícono |
|--------|-----------|-------|
| > 100% | 🟥 CRÍTICA | ⚠️ |
| 50-100% | 🟧 Alta | ⚠️ |
| < 50% | 🟨 Media | ⚠ |

---

## ⌨️ ATAJOS

| Función | Ubicación |
|---------|-----------|
| Top Clientes | 2º elemento |
| Anomalías | 3º elemento |
| Cola Chart | 4º elemento |
| Equipo Chart | 5º elemento |

---

## ✅ VALIDACIONES

- ✅ Sin datos → Muestra mensaje
- ✅ Datos incompletos → Se ignora ese campo
- ✅ Filtros → Se respetan en análisis
- ✅ Recarga → Funciona bien
- ✅ Móvil → Responsive

---

## 🚫 LIMITACIONES

- Máx 5 clientes mostrados (by design)
- Max 3 anomalías mostradas (las más críticas)
- Anomalías por día (no hourly)
- Offline only (sin APIs)

---

## 📋 CAMPOS REQUERIDOS

| Campo | Ejemplo | Mapeo |
|-------|---------|-------|
| Fecha | 2025-01-23 | "Created On" |
| Cola | SES | "Queue" |
| Equipo | HUM | "Equipment" |
| Cliente | ABC Corp | "Customer" |

---

## 🐛 TROUBLESHOOTING

| Síntoma | Causa | Solución |
|---------|-------|----------|
| Sin datos | Filtro vacío | Amplía fechas |
| Números extraños | Datos duplicados | Limpia CSV |
| Gráficos lentos | Muchos datos | Filtra por período |
| Colores raros | Cache navegador | F5 → Recarga |

---

## 💡 TIPS

1. **Período de análisis**: Mínimo 30 días para anomalías precisas
2. **VIP Detection**: Busca cliente con > 30% del total
3. **Picos anómalos**: Investiga causa (evento, error)
4. **Carga equilibrada**: Idealmente colas no > 40% cada una
5. **Export**: Captura screenshot → Incluir en reportes

---

## 🎓 CONCEPTOS CLAVE

- **Mean**: Promedio de casos/día
- **Sigma (σ)**: Desviación estándar (variabilidad)
- **Anomalía**: Dato > 1.5σ del promedio
- **VIP Client**: Top 1-2 clientes por volumen
- **Distribución**: Proporción de carga

---

## 📞 AYUDA RÁPIDA

**¿Qué significa "PICO CRÍTICA"?**
→ Un día tuvo 100%+ más casos que el promedio

**¿Por qué solo 5 clientes?**
→ Para enfoque en VIPs y legibilidad

**¿Qué pasa con datos viejos?**
→ Se incluyen en análisis (no hay date limit)

**¿Puedo cambiar colores?**
→ Sí, busca en código HTML los colores hex

**¿Funciona en móvil?**
→ Sí, 100% responsive. Optimizado para todos.

---

## 🚀 SIGUIENTES PASOS

1. **Ahora**: Explora Insights con tus datos
2. **Después**: Identifica 5 mejoras
3. **Luego**: Agrega alertas automáticas
4. **Finalmente**: Integra a reportes ejecutivos

---

## 📎 CHEAT SHEET

```javascript
// Ver en consola (F12):
filteredData.length           // Total casos
console.log(charts)           // Objetos gráficos
$('topClientsContainer')      // Elemento HTML

// Funciones principales:
updateInsights()              // Recarga todo
renderTopClients()            // Solo clientes
renderAnomalies()             // Solo anomalías
renderInsightCharts()         // Solo gráficos
updateInsightKPIs()           // Solo KPIs
```

---

**Imprime esta página como referencia rápida.** 🖨️

*v1.0 - Production Ready*
