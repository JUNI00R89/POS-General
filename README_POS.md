# 🛒 POS Universal

<div align="center">

![POS Universal](https://img.shields.io/badge/POS-Universal-2D6A4F?style=for-the-badge&labelColor=1A1916)
![Vanilla JS](https://img.shields.io/badge/Vanilla-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Sin servidor](https://img.shields.io/badge/Sin_servidor-100%25_local-brightgreen?style=for-the-badge&labelColor=1B4332)
![Responsive](https://img.shields.io/badge/Responsive-Móvil_%26_Desktop-blue?style=for-the-badge&labelColor=1A1916)

**Sistema de punto de venta completo que corre directo en el navegador.**  
Sin instalación, sin servidor, sin internet — tus datos siempre en tu dispositivo.

</div>

---

## ¿Qué es?

POS Universal es un sistema de caja registradora y administración de ventas que funciona completamente en el navegador usando `localStorage`. No necesita backend, base de datos ni conexión a internet. Ideal para tiendas pequeñas, negocios locales y emprendedores.

---

## Páginas del sistema

| Archivo | Función |
|---|---|
| `index.html` | Pantalla de inicio con stats del día y accesos rápidos |
| `pos.html` | Caja registradora — registrar ventas, cobrar, gestionar catálogo |
| `panel.html` | Panel del dueño — métricas, gráficas, historial y exportación |

---

## Funcionalidades

### 🖥️ Caja (POS)
- Registrar ventas con múltiples productos
- Catálogo de productos con nombre, precio y categoría
- Cálculo automático de cambio
- Nombre del cliente por venta
- Guardar ventas pendientes
- Imprimir ticket

### 📊 Panel del dueño
- KPIs en tiempo real: total vendido, transacciones, ticket promedio, unidades
- Comparativa vs período anterior (▲ ▼ porcentaje)
- Gráfica de ventas por hora / día / mes
- Desglose por categoría con porcentajes
- Top 10 productos más vendidos con medallas 🥇🥈🥉
- Heatmap de actividad por hora del día
- Historial completo con búsqueda, filtros y paginación
- Exportar CSV de cualquier período

### ⚙️ Configuración
- Nombre del negocio personalizable
- Color de acento y fondo a elección
- Modo claro / oscuro
- Moneda y separador numérico (Colombia / internacional)
- Color de topbar

---

## Períodos de análisis

```
Hoy      → ventas del día actual vs ayer
Semana   → últimos 7 días vs semana anterior
Mes      → mes actual vs mes anterior
Todo     → desde el primer registro
```

---

## Tecnologías

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/LocalStorage-Sin_servidor-2D6A4F?style=flat-square)

- **Fuentes:** JetBrains Mono · DM Sans (Google Fonts)
- **Almacenamiento:** `localStorage` — clave `pos_universal_v1`
- **Sin dependencias** — cero librerías externas, cero frameworks
- **Sin backend** — 100% del lado del cliente

---

## Instalación

No hay instalación. Solo descarga los 3 archivos y ábrelos en tu navegador:

```bash
# Clona el repositorio
git clone https://github.com/JUNI00R89/pos-universal

# Abre el archivo de inicio
open index.html
```

> ⚠️ Los tres archivos (`index.html`, `pos.html`, `panel.html`) deben estar en la **misma carpeta** para que los links internos funcionen.

---

## Estructura de datos

Todo se guarda en una sola clave de `localStorage`:

```json
{
  "config": {
    "name": "Mi Negocio",
    "accent": "#2D6A4F",
    "bg": "#F5F4F0",
    "topbar": "#1A1916",
    "dark": false,
    "currency": "$",
    "sep": "co"
  },
  "products": [
    { "id": "...", "name": "Producto", "price": 5000, "catId": "..." }
  ],
  "categories": [
    { "id": "...", "name": "Categoría", "color": "#2D6A4F" }
  ],
  "sales": [
    {
      "id": "...",
      "client": "Cliente",
      "date": "2025-05-22 10:30",
      "ts": 1747900200000,
      "items": [{ "name": "Producto", "price": 5000, "qty": 2 }],
      "total": 10000,
      "pago": 20000,
      "change": 10000,
      "status": "cobrado"
    }
  ]
}
```

---

## Exportación CSV

Desde el Panel o desde el inicio puedes exportar un CSV con todas las ventas del período seleccionado:

```
ID, Cliente, Fecha, Productos, Total, Recibido, Cambio, Estado
```

Compatible con Excel, Google Sheets y cualquier software de hojas de cálculo.

---

## Responsive

| Pantalla | Comportamiento |
|---|---|
| Desktop (> 1100px) | Layout completo con sidebar y 4 KPIs en fila |
| Tablet (640–1100px) | KPIs en 2 columnas, gráfica sin sidebar |
| Móvil (< 640px) | 1 columna, heatmap reducido a 12 horas |

---

## Autor

Desarrollado por **Frank Junior Benítez Mosquera**  
📍 Medellín, Antioquia  
🐙 [github.com/JUNI00R89](https://github.com/JUNI00R89)  
📧 [frankjunior5400@gmail.com](mailto:frankjunior5400@gmail.com)

---

<div align="center">

Hecho a mano ✦ © 2025 Frank Junior Benítez Mosquera

</div>
