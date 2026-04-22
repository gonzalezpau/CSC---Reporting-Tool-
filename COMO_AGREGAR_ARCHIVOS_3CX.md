# Cómo agregar archivos de 3CX al panel

## Pasos simples:

### 1. Coloca el archivo Excel en la carpeta "3CX DATA/"
   - El archivo debe estar dentro de la carpeta "3CX DATA"
   - Puede tener cualquier nombre (ej: `enero25.xlsx`, `Vista General Cola Agentes CSC Mensual_febrero25.xlsx`)

### 2. Edita el archivo `Panel Oficial Csc.html`
   - Abre con cualquier editor de texto (Bloc de notas, VS Code, etc.)
   - Busca la sección que dice: `const CX_STATIC_FILES = [`
   - Está aproximadamente en la línea 8430

### 3. Agrega una línea con tu archivo
```javascript
const CX_STATIC_FILES = [
  { file: 'enero25.xlsx', label: 'Enero 2025' },
  { file: 'febrero25.xlsx', label: 'Febrero 2025' },
  // Agregar más aquí...
];
```

### 4. Formato:
```javascript
{ file: 'nombre_del_archivo.xlsx', label: 'Texto que aparece en el selector' },
```

**IMPORTANTE:** No olvides la coma al final de cada línea (excepto la última).

### 5. Guarda y abre el HTML
   - Guarda los cambios
   - Abre `Panel Oficial Csc.html` en el navegador
   - El nuevo mes aparecerá en el selector

## Ejemplo completo:
```javascript
const CX_STATIC_FILES = [
  { file: 'enero25.xlsx', label: 'Enero 2025' },
  { file: 'febrero25.xlsx', label: 'Febrero 2025' },
  { file: 'marzo25.xlsx', label: 'Marzo 2025' },
  { file: 'Vista General Cola Agentes CSC Mensual_abril25.xlsx', label: 'Abril 2025' }
];
```

## Ventajas:
✅ No necesita servidor local ni Python
✅ Funciona abriendo directamente el HTML
✅ Los archivos están en OneDrive compartido
✅ Solo editas una línea cuando agregas un archivo nuevo
