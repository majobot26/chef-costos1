# 🍽 CHEF-COSTOS — Control Gastronómico

> **Reto 2 | Gastronomía y Costos**  
> Sistema End-to-End de gestión de ingredientes, platos, recetas y alertas de inflación para cocinas profesionales.

---

## 📋 Descripción del Proyecto

**Chef-Costos** es un sistema de control de costos gastronómicos desarrollado en Python que permite registrar ingredientes con sus precios históricos y de mercado, gestionar platos y sus recetas, calcular el costo real de cada plato y generar alertas automáticas cuando el precio de un ingrediente supera el umbral de inflación definido.

El proyecto implementa una arquitectura **End-to-End** completa:

```
VS Code (Python) → SQLite (Base de Datos) → Tkinter (GUI) → Excel (Análisis de Costos)
```

---

## 🗂 Estructura del Proyecto

```
ChefCostos/
├── main.py                        # Orquestador principal
├── README.md                      # Este archivo
├── ChefCostos_PowerBI.xlsx        # Reporte de costos en Excel
│
├── Backend/                       # Lógica de negocio y base de datos
│   ├── datos.py                   # Datos iniciales y constantes
│   ├── ingredientes.py            # Gestión de ingredientes e inflación
│   ├── platos.py                  # Gestión de platos y cálculo de costos
│   ├── recetas.py                 # Gestión de recetas
│   ├── alertas.py                 # Alertas automáticas de inflación
│   └── chef_costos.db             # Base de datos SQLite
│
└── Frontend/                      # Interfaz gráfica
    ├── interfaz.py                # GUI Tkinter completa
    └── imagenes/
        └── logo.png               # Logo generado con Pillow
```

---

## ⚙️ Requisitos

- Python **3.10+**
- Librerías necesarias:

```bash
pip install pillow
```

> Las demás librerías (`tkinter`, `sqlite3`) vienen incluidas con Python.

---

## 🚀 Instalación y Ejecución

**1. Clona el repositorio:**
```bash
git clone https://github.com/tu-usuario/chef-costos.git
cd chef-costos
```

**2. Instala dependencias:**
```bash
pip install pillow
```

**3. Ejecuta el sistema:**
```bash
python main.py
```

La base de datos se crea automáticamente con datos iniciales en el primer arranque.

---

## 🖥 Interfaz Gráfica (Tkinter + Pillow)

La GUI cuenta con **4 módulos** accesibles desde la barra de navegación:

### 🥬 Ingredientes
- Registro de ingredientes con precio histórico y precio de mercado
- Cálculo automático de inflación al registrar
- Alerta automática si la inflación supera el umbral definido
- Actualización de precio de mercado por ID
- Tabla con indicador visual de alerta por ingrediente

### 🍽 Platos
- Registro de platos con categoría
- Cálculo del costo total basado en los ingredientes de su receta
- Precio de venta sugerido con margen de ganancia aplicado
- Vista de todos los platos con costos calculados

### 📋 Recetas
- Asociación de ingredientes a platos con cantidad exacta
- Cálculo del costo parcial por ingrediente en la receta
- Vista completa de todas las recetas registradas

### 🔔 Alertas
- Historial de alertas de inflación generadas automáticamente
- Detección manual de ingredientes con alta inflación
- Umbral configurable desde `datos.py`

---

## 🗄 Base de Datos (SQLite)

### Tablas

| Tabla | Descripción |
|---|---|
| `ingredientes` | Nombre, unidad, precio histórico y precio de mercado |
| `platos` | Nombre y categoría del plato |
| `recetas` | Relación plato-ingrediente con cantidad |
| `alertas` | Historial de alertas de inflación generadas |

### Diagrama de relaciones

```
platos (id) ──→ recetas (id_plato)
ingredientes (id) ──→ recetas (id_ingrediente)
ingredientes (id) ──→ alertas (id_ingrediente)
```

---

## 📊 Lógica de Costos y Alertas

### Cálculo de inflación
```
inflación (%) = (precio_mercado - precio_histórico) / precio_histórico × 100
```

### Alerta automática
Se genera una alerta cuando:
```
inflación > UMBRAL_INFLACION (definido en datos.py)
```

### Cálculo de precio de venta
```
costo_total = suma(precio_mercado_ingrediente × cantidad) por receta
precio_venta = costo_total × (1 + margen_ganancia)
```

### Categorías de platos disponibles
- Entrada
- Plato fuerte
- Postre
- Bebida
- Menú del día

---

## 🔒 Seguridad y Validaciones

Todos los formularios implementan validación con `try-except` y `messagebox`:

- ✅ Campos obligatorios vacíos
- ✅ Precios deben ser números positivos
- ✅ Cantidades deben ser números positivos
- ✅ Selección obligatoria de categoría
- ✅ Alertas automáticas de inflación al registrar

---

## 👥 Módulos del Backend

| Archivo | Clase | Responsabilidad |
|---|---|---|
| `ingredientes.py` | `GestorIngredientes` | CRUD de ingredientes, cálculo de inflación |
| `platos.py` | `GestorPlatos` | CRUD de platos, cálculo de costos y precio de venta |
| `recetas.py` | `GestorRecetas` | CRUD de recetas, costo parcial por ingrediente |
| `alertas.py` | `GestorAlertas` | Registro y consulta de alertas de inflación |
| `datos.py` | — | Datos semilla, categorías, umbrales |

---

## 📌 Tecnologías Utilizadas

| Tecnología | Uso |
|---|---|
| Python 3.10+ | Lenguaje principal |
| SQLite3 | Base de datos relacional |
| Tkinter | Interfaz gráfica |
| Pillow | Procesamiento de imagen / logo |
| openpyxl | Reporte de costos en Excel |

---

## 👩‍💻 Autoras
maria jose botero
maria juliana mejia 

**Reto 2 — Gastronomía "Chef-Costos"**  
Curso: Programacion y desiciones  
Arquitectura End-to-End: VS Code → SQLite → Tkinter → Excel
