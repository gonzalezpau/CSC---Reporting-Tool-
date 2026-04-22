# 🔧 Documentación Técnica - Insights Avanzados

## Arquitectura del Sistema

### Flujo de Datos

```
filteredData (Global Array)
    ↓
updateAll() → updateInsights()
    ↓
    ├→ renderTopClients() → HTML Cards
    ├→ renderAnomalies() → HTML Cards
    ├→ renderInsightCharts() → Chart.js Instances
    └→ updateInsightKPIs() → Animated Values
```

### Estado Global

```javascript
// Gráficos almacenados en:
charts.insightsQueue   // Chart.js Bar Chart
charts.insightsEquipment // Chart.js Doughnut Chart

// IDs de elementos HTML:
#insightsTotalCases      // Animated number
#insightsUniqueClients   // Animated number
#insightsDaysData        // Animated number

#topClientsContainer     // Dynamic card grid
#anomaliesContainer      // Dynamic card grid

#chartInsightsQueue      // Canvas element
#chartInsightsEquipment  // Canvas element
```

---

## Funciones Detalladas

### 1. `renderTopClients(data = filteredData, limit = 5)`

**Propósito**: Genera tarjetas HTML para top N clientes

**Entrada**:
```javascript
data: Array<Object>  // Rows de datos
limit: Number        // Máximo de clientes (default: 5)
```

**Lógica**:
```
1. Obtén container (#topClientsContainer)
2. Si no hay datos, muestra "Sin datos disponibles"
3. Llama getTopClients(data, limit)
4. Para cada cliente:
   - Calcula porcentaje del total
   - Asigna color (rotando 5 colores corporativos)
   - Genera tarjeta HTML con:
     * Nombre cliente (truncado a 25 chars)
     * Cantidad de casos
     * Barra de progreso
     * Porcentaje del total
5. Inserta HTML en container
```

**Salida**: HTML cards en DOM

**Colores**:
- `#1f8ac0` (Azul)
- `#4db27a` (Verde)
- `#f97316` (Naranja)
- `#8b5cf6` (Púrpura)
- `#ec4899` (Rosa)

**Estilos**:
```css
Background: Gradiente 15% opacity del color
Border: Color con 30% opacity
Padding: 12px
Radius: 8px
```

---

### 2. `renderAnomalies(data = filteredData)`

**Propósito**: Renderiza anomalías detectadas

**Lógica**:
```
1. Obtén container (#anomaliesContainer)
2. Si no hay datos, muestra "Sin datos disponibles"
3. Llama calculateAnomalies(data)
4. Si no hay anomalías, muestra checkmark "✓ Actividad normal"
5. Para cada anomalía (máx 3):
   - Formatea fecha (formato: "ene 23")
   - Determina tipo (pico → 📈 / caída → 📉)
   - Calcula severidad: |count - avg| / avg
   - Asigna nivel:
     * > 100%: ⚠️ CRÍTICA
     * 50-100%: ⚠️ Alta
     * < 50%: ⚠ Media
   - Genera tarjeta HTML con:
     * Icono tipo + label (PICO/CAÍDA)
     * Fecha
     * Badge severidad
     * Cantidad de casos
     * Promedio para comparación
6. Inserta HTML en container
```

**Color por Tipo**:
- Pico: Rojo `#ef4444`
- Caída: Naranja `#f97316`

---

### 3. `renderInsightCharts()`

**Propósito**: Crea gráficos de distribución

#### SubFunción A: Queue Distribution

```javascript
// Conteo por cola
sesCount = r['Queue'].includes('SES') ? +1 : 0
sptCount = r['Queue'].includes('SPT') ? +1 : 0
// ... etc

// Genera gráfico
Chart.js (type: 'bar')
  - X axis: ["SES", "SPT", "L1", "L2"]
  - Y axis: [count1, count2, count3, count4]
  - Colors: [#1f8ac0, #4db27a, #f97316, #8b5cf6]
  - Options: getEnhancedOptions() + tooltips
```

#### SubFunción B: Equipment Distribution

```javascript
// Conteo por equipo
humCount = r['Equipment'].includes('HUM') ? +1 : 0
// ... etc

// Genera gráfico
Chart.js (type: 'doughnut')
  - Labels: ["HUM", "URI", "OSNA", "OTROS"]
  - Data: [count1, count2, count3, count4]
  - Colors: [#1f8ac0, #4db27a, #f97316, #8b5cf6]
  - Cutout: 60%
```

**Destrucción Previa**:
```javascript
if (charts.insightsQueue) charts.insightsQueue.destroy()
if (charts.insightsEquipment) charts.insightsEquipment.destroy()
```

---

### 4. `updateInsightKPIs()`

**Propósito**: Actualiza tarjetas de resumen con animación

**Proceso**:

#### KPI 1: Total de Casos
```javascript
total = filteredData.length
animateValue('insightsTotalCases', currentValue, total)
```

#### KPI 2: Clientes Únicos
```javascript
const uniqueClients = new Set()
const customerField = Object.keys(filteredData[0]).find(
  k => k.toLowerCase().includes('customer')
)

filteredData.forEach(r => {
  const client = String(r[customerField] || 'N/A').trim()
  if (client && !['Sin Cliente', 'N/A'].includes(client)) {
    uniqueClients.add(client)
  }
})

animateValue('insightsUniqueClients', currentValue, uniqueClients.size)
```

#### KPI 3: Días con Datos
```javascript
const daysSet = new Set()
filteredData.forEach(r => {
  const d = parseExcelDate(r['Created On'])
  if (d) daysSet.add(d.toISOString().split('T')[0])
})

animateValue('insightsDaysData', currentValue, daysSet.size)
```

**Animación**: Uso de `animateValue()` (existente, 700ms duración)

---

### 5. `updateInsights()`

**Propósito**: Orquestador de todas las funciones

```javascript
function updateInsights() {
  renderTopClients()      // Tarjetas clientes
  renderAnomalies()       // Tarjetas anomalías
  renderInsightCharts()   // Gráficos
  updateInsightKPIs()     // Animaciones KPI
}
```

**Llamada desde**: `updateAll()` (línea ~2843)

---

## Helper Functions (Reutilizadas)

### `getTopClients(data, limit = 5)`

**Retorna**:
```javascript
[
  { name: "Cliente A", count: 150 },
  { name: "Cliente B", count: 120 },
  ...
]
```

**Lógica**:
1. Mapea todos los customers → count
2. Ordena descendente por count
3. Retorna slice(0, limit)

---

### `calculateAnomalies(data)`

**Retorna**:
```javascript
{
  anomalies: [
    { date: "2025-01-23", count: 250, type: "pico" },
    { date: "2025-01-15", count: 10, type: "caída" }
  ],
  avg: 100
}
```

**Estadística**:
```
mean = Σ counts / n
stdDev = √(Σ(count - mean)² / n)
threshold = mean ± 1.5 * stdDev

anomalía si: |count - mean| > 1.5 * stdDev
```

---

### `calculateTrend(currentCount, previousCount)`

**Retorna**:
```javascript
{
  pct: "25.5",          // Porcentaje cambio
  trend: "up",          // "up" | "down" | "neutral"
  sign: "↑",            // Visual indicator
  color: "#4db27a"      // Green | Red | Gray
}
```

---

### `parseExcelDate(dateValue)`

**Convierte**: Excel date serial → JavaScript Date

**Usado en**: Cálculos de anomalías, días únicos

---

## HTML Structure

### KPI Cards Section
```html
<div style="grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))">
  <div style="background: gradient; color: white; padding: 16px;">
    <div>Label (Total de Casos, etc)</div>
    <div id="insightsTotalCases">-</div>
  </div>
  <!-- Repetir para 3 cards -->
</div>
```

### Top Clients Container
```html
<div id="topClientsContainer">
  <!-- Dinamically generated cards -->
  <div style="background: gradientColor15%;">
    <div>Client Name</div>
    <div>XXX casos</div>
    <div style="progress bar"></div>
    <div>XX% del total</div>
  </div>
</div>
```

### Anomalies Container
```html
<div id="anomaliesContainer">
  <!-- Similar structure -->
  <div style="background: colorPico/Caida15%;">
    <div>📈/📉 PICO/CAÍDA</div>
    <div>Fecha</div>
    <div>Badge Severidad</div>
    <div>Metrics</div>
  </div>
</div>
```

### Chart Containers
```html
<canvas id="chartInsightsQueue"></canvas>
<canvas id="chartInsightsEquipment"></canvas>
```

---

## CSS Styling

### Animaciones
```css
@keyframes slideInUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeInScale {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}
```

### Delays Staggered
```css
#topClientsContainer > div:nth-child(1) { animation-delay: 0.1s; }
#topClientsContainer > div:nth-child(2) { animation-delay: 0.2s; }
/* ... etc ... */
```

---

## Error Handling

### Validaciones en Cada Función

```javascript
// renderTopClients
if (!container || !filteredData.length) {
  container.innerHTML = '<p>Sin datos disponibles</p>'
  return
}

// renderInsightCharts
if (!qCanvas || !eCanvas || !filteredData.length) return

// updateInsightKPIs
if (!totalEl || !clientsEl || !daysEl) return
```

### Graceful Degradation

- Si faltan campos de datos → Se ignoran
- Si no hay gráfico canvas → No renderiza
- Si datos vacíos → Muestra mensaje "Sin datos"

---

## Performance Considerations

### Optimizaciones

1. **Destrucción de Charts**: Evita memory leak
```javascript
if (charts.insightsQueue) charts.insightsQueue.destroy()
```

2. **Caché de customerField**: Una búsqueda, reutilizado
```javascript
const customerField = Object.keys(filteredData[0])...
filteredData.forEach(...) // Usa en loop
```

3. **Set para Unique**: O(1) lookup vs Array
```javascript
const uniqueClients = new Set()
```

### Complejidad Temporal

| Función | Complejidad | Operaciones |
|---------|------------|-------------|
| renderTopClients | O(n log n) | Sort + render |
| renderAnomalies | O(n) | Iterate + filter |
| renderInsightCharts | O(n) | Iterate 2x |
| updateInsightKPIs | O(n) | Iterate 3x |

---

## Integración con Sistema

### En `updateAll()` Flow
```javascript
function updateAll() {
  destroyCharts()
  updateKPIs()
  updateCharts()
  updateProfessionals()
  updateClientView()
  updateHeatmap()
  updateInsights()  // ← AQUÍ
  updateTable()
}
```

### Chart Global Object
```javascript
const charts = {
  daily: Chart,
  groups: Chart,
  ...
  insightsQueue: Chart,      // NEW
  insightsEquipment: Chart   // NEW
}
```

---

## Testing Checklist

- [ ] Carga datos Excel con campo Customer
- [ ] Filtra por fecha/equipo/cola
- [ ] KPI cards animan correctamente
- [ ] Top clientes se muestran (máx 5)
- [ ] Anomalías detectan picos/caídas
- [ ] Gráficos se renderizan sin errores
- [ ] Hover muestra tooltips correcto
- [ ] Responsive en móvil/tablet/desktop
- [ ] Sin datos → Muestra mensaje
- [ ] Recarga página → Funciona bien
- [ ] Cambio filtros → Todo actualiza

---

## Future Enhancements

1. **PDF Export**: Incluir insights en exportación
2. **Drill-down**: Click cliente → Detalles
3. **Time Series**: Animación de evolución temporal
4. **Alerts**: Notificaciones de anomalías
5. **ML Predictions**: Forecast de tendencias
6. **Custom Metrics**: Permitir user-defined KPIs

---

## Browser Compatibility

- **Chrome**: ✅ 100% compatible
- **Firefox**: ✅ 100% compatible
- **Safari**: ✅ 100% compatible
- **Edge**: ✅ 100% compatible
- **IE11**: ❌ No soportado (WebGL Charts)

---

## Dependencies

- **Chart.js**: Global `Chart` object (ya incluido)
- **Excel Parser**: `parseExcelDate()` function (ya existe)
- **DOM Helper**: `$()` function (ya existe)
- **Animation**: `animateValue()` function (ya existe)

---

## File Changes Summary

**Archivo Modificado**: `Panel Oficial Csc.html`

**Líneas Agregadas**: ~250 (funciones + HTML + CSS)

**Líneas Modificadas**: 3 (botón sidebar + updateAll + estilos)

**Cambios**:
- ✅ Nuevo botón en sidebar (#1755)
- ✅ Nuevo section #section-insights con estructura HTML
- ✅ 5 funciones nuevas JavaScript
- ✅ Animaciones y estilos CSS nuevos
- ✅ Integración en updateAll()

---

**Fin de Documentación Técnica** 🎓
