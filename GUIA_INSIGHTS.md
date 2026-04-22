# 📊 Guía de Uso - Sección Insights Avanzados

## ¿Qué es Insights Avanzados?

La sección **Insights Avanzados** es un nuevo módulo de análisis automático que proporciona inteligencia operacional en tiempo real. Permite:

- 🔍 **Identificar** clientes principales automáticamente
- ⚠️ **Detectar** anomalías en patrones de actividad
- 📊 **Visualizar** distribuciones de carga de trabajo
- 📈 **Analizar** tendencias sin configuración manual

---

## 📍 Cómo Acceder

### Paso 1: Abrir el Dashboard
1. Abre `Panel Oficial Csc.html` en tu navegador
2. Carga tu archivo de datos (Excel)

### Paso 2: Navegar a Insights
- En la **sidebar izquierda**, busca el botón con emoji 📊
- Haz click en **"📊 Insights"**
- Se abre la sección de análisis avanzado

### Paso 3: Explorar los Análisis
La sección se divide en 4 partes principales:

---

## 📋 Componentes Principales

### 1️⃣ KPI Summary Cards (Arriba)

Tres tarjetas de resumen con gradientes corporativos:

| Card | Significado | Uso |
|------|-------------|-----|
| **Total de Casos** | Todos los casos en tu rango filtrado | Ver volumen total |
| **Clientes Únicos** | Número distinto de customers | Medir diversidad de clientes |
| **Días con Datos** | Fechas únicas en tu dataset | Amplitud temporal |

**💡 Tip**: Usa estos números para contexto rápido. Los valores se actualizan con tus filtros.

---

### 2️⃣ Top Clientes por Volumen

**¿Qué muestra?**
- Los 5 clientes con más casos
- Cantidad de casos por cliente
- Porcentaje del total

**Cómo leerlo:**
```
🏥 Cliente 1: 150 casos = 35% del total
🏥 Cliente 2: 120 casos = 28% del total
...
```

**Uso Operacional:**
- Identificar clientes clave para negociación
- Detectar concentración de demanda
- Priorizar recursos por cliente importante

**📊 Visualización:**
- Barra de progreso por cliente
- Código de colores alternos (Azul, Verde, Naranja, Púrpura, Rosa)
- Responsive: 1 card en móvil, múltiples en desktop

---

### 3️⃣ Anomalías Detectadas

**¿Qué detecta?**
- **PICOS (📈)**: Días con actividad anormalmente alta (rojo)
- **CAÍDAS (📉)**: Días con actividad anormalmente baja (naranja)

**Cómo se calcula:**
```
- Promedio diario de casos = X
- Desviación estándar = σ
- Anomalía = Día con casos > X + 1.5σ o < X - 1.5σ
```

**Interpretación:**
```
⚠️ CRÍTICA:  Cambio > 100% vs promedio
⚠️ Alta:     Cambio 50-100% vs promedio
⚠ Media:     Cambio 20-50% vs promedio
```

**Uso Operacional:**
- Investigar causas de picos (evento especial, error, etc.)
- Identificar problemas de capacidad
- Planificar staffing para días anómalos
- Documentar eventos significativos

---

### 4️⃣ Distribución por Cola

**Gráfico de barras** mostrando casos por tipo de cola:

- **SES**: Sistema de escalado (color azul)
- **SPT**: Soporte técnico (color verde)
- **L1/L2**: Niveles de escalación (naranja/púrpura)

**Lectura:**
- Altura = cantidad de casos
- Compara carga entre colas
- Identifica cuellos de botella

---

### 5️⃣ Distribución por Equipo

**Gráfico de anillo (Doughnut)** mostrando composición de equipos:

- **HUM**: Hematología (azul)
- **URI**: Uroanálisis (verde)
- **OSNA**: Analizador (naranja)
- **OTROS**: Resto de equipos (púrpura)

**Lectura:**
- Sector del anillo = equipo
- Tamaño = proporción de casos
- % exacto en tooltip (hover)

---

## 🎯 Ejemplos de Uso

### Ejemplo 1: Identificar Cliente VIP
```
ACCIÓN: Abro Insights > busco Top Clientes
RESULTADO: "Cliente X = 35% de todos los casos"
DECISIÓN: Asignar recursos dedicados a Cliente X
```

### Ejemplo 2: Investigar Día Anómalo
```
ACCIÓN: Veo "Martes 23 de enero = PICO CRÍTICO (250 casos)"
BÚSQUEDA: 
  - ¿Hubo evento especial ese día?
  - ¿Se rompió equipo?
  - ¿Error en filtrado de datos?
ACCIÓN: Documenta el evento en bitácora
```

### Ejemplo 3: Planeamiento de Capacidad
```
ACCIÓN: Veo "Distribución por Equipo"
RESULTADO: "HUM = 40%, URI = 35%, OSNA = 20%, OTROS = 5%"
DECISIÓN: Priorizar mantenimiento de HUM y URI
```

---

## 🔄 Cómo Funcionan los Filtros

**✅ Los Insights respetan TODOS tus filtros:**

```
Si filtras:
- Fecha: "01/01 - 31/01"
- Equipo: "HUM"
- Cola: "SES"

Entonces Insights muestra SOLO:
- Casos HUM en cola SES en enero
- Top Clientes para ese subset
- Anomalías en ese período
- Distribución de ese subset
```

**💡 Ventaja**: Analiza cualquier subset de datos de igual forma.

---

## 📱 Responsive Design

- **Móvil**: Cards apiladas, 1 por fila
- **Tablet**: 2-3 cards por fila
- **Desktop**: 3+ cards por fila, gráficos en paralelo

**👍 Todo se ajusta automáticamente al tamaño de pantalla.**

---

## ⚙️ Configuración Técnica

No hay configuración necesaria. Insights funciona automáticamente con:

| Componente | Requisito |
|-----------|-----------|
| **Fecha** | Columna "Created On" (Excel) |
| **Cola** | Columna "Queue" (Excel) |
| **Equipo** | Columna "Equipment" (Excel) |
| **Cliente** | Auto-detecta "Customer" o similar |

**Si falta algún campo:**
- Se ignora gracefully
- Los gráficos que dependan de ese campo no se muestran
- El resto continúa funcionando

---

## 🎨 Interpretación de Colores

### Por Tipo de Card
- **Gradiente Azul-Verde**: KPI Total (casos)
- **Gradiente Naranja-Rojo**: KPI Clientes
- **Gradiente Púrpura-Gris**: KPI Días

### Por Cliente (Tarjetas)
- Colores corporativos alternos para diferenciación visual

### Por Anomalía
- **Rojo (#ef4444)**: Pico crítico
- **Naranja (#f97316)**: Caída significativa

### Por Gráfico
- **Azul**: SES, HUM (primario)
- **Verde**: SPT, URI (secundario)
- **Naranja**: L1, OSNA (terciario)
- **Púrpura**: L2, Otros (cuaternario)

---

## 📊 Datos Mostrados

### Top Clientes
- **Máximo**: 5 clientes (los con más casos)
- **Mínimo**: 1 cliente (si solo hay uno)
- **Orden**: Descendente por volumen

### Anomalías
- **Máximo**: 3 anomalías (las más significativas)
- **Orden**: Por magnitud de desviación
- **Período**: Últimos 90 días de datos (configurable)

### Distribuciones
- **Todas las colas/equipos** con al menos 1 caso
- **Orden**: Alfabético (para consistencia)

---

## 🔧 Troubleshooting

| Problema | Causa | Solución |
|----------|-------|----------|
| "Sin datos disponibles" | No hay datos en rango | Verifica filtros de fecha |
| Cards no actualizan | Filtro muy restrictivo | Amplía rango de fechas/equipos |
| Gráficos no se ven | Canvas no renderizó | Recarga página (F5) |
| Números incorrectos | Datos duplicados | Limpia datos de origen |

---

## 🚀 Tips Profesionales

1. **Exporta insights**: Captura pantalla → Incl. en reportes ejecutivos
2. **Período histórico**: Cambia filtro de fecha → Compara períodos
3. **Deep dive**: Haz click en cliente → Va a sección detallada (futuro)
4. **Dashboard mental**: Memoriza top 5 clientes → Conversación con mgmt
5. **Alertas**: Si ves anomalía crítica → Invest. inmediatamente

---

## 📞 Support

Si tienes preguntas sobre Insights:
- **Qué significa este número**: Revisa sección "Componentes Principales"
- **Cómo se calcula**: Revisa sección "Anomalías Detectadas"
- **No funciona**: Verifica que datos tengan campos requeridos

---

**¡Listo! Ahora explora los Insights de tu CSC.** 📊✨
