# 📱 SIMULACRO DE EXAMEN - GESTIÓN DE EMPLEADOS
## App "EmpleadosApp" - Guía Completa

---

## 📋 ÍNDICE
1. Enunciado del Examen
2. Estructura del Proyecto
3. Guía de Implementación Paso a Paso
4. Código de Referencia
5. Criterios de Evaluación

---

# 1. ENUNCIADO DEL EXAMEN

## Descripción General
Crear una aplicación Android de gestión de empleados con 3 pantallas:
- Pantalla 1: Registro de empleados (XML)
- Pantalla 2: Lista de empleados (XML + RecyclerView)
- Pantalla 3: Detalle de empleado (Jetpack Compose)

---

## PANTALLA 1: Registro de Empleados (XML + View Binding)

### Requisitos de UI:

**Elementos necesarios:**

1. **Spinner de Departamentos:**
    - Opciones: "Recursos Humanos", "Tecnología", "Ventas", "Marketing"
    - Debe mostrar un Toast al cambiar de selección

2. **EditText para Nombre:**
    - Tipo: text
    - Hint: "Nombre"

3. **EditText para Apellidos:**
    - Tipo: text
    - Hint: "Apellidos"

4. **EditText para Sueldo:**
    - Tipo: numberDecimal
    - Hint: "Sueldo (€)"

5. **Spinner de Foto:**
    - Opciones: "Foto Empleado 1", "Foto Empleado 2", "Foto Empleado 3"

6. **Botón REGISTRAR:**
    - Valida que todos los campos estén completos
    - Valida que el sueldo sea > 0
    - Guarda en la base de datos
    - Muestra Toast de confirmación

7. **Botón VER LISTA DE EMPLEADOS:**
    - Navega a la Pantalla 2 mediante Intent

### Requisitos de Layout:
- Contenedor principal: **LinearLayout Vertical**
- Agrupar Nombre + Apellidos en: **LinearLayout Horizontal**
- Usar **View Binding** (NO findViewById)

---

## PANTALLA 2: Lista de Empleados (XML + RecyclerView)

### Requisitos de UI:

**RecyclerView con Cards:**

Cada card debe mostrar:
- **ImageView:** Foto del empleado
- **TextView:** Nombre completo (nombre + apellidos)
- **TextView:** Departamento
- **TextView:** Sueldo formateado (ej: "1.500,00 €")
- **Botón "VER DETALLE":** Navega a Pantalla 3

**Botón VOLVER:**
- Vuelve a la Pantalla 1

### Requisitos de Layout:
- Item del RecyclerView: **RelativeLayout**
- Card: **CardView** de Material Design
- Usar **View Binding**

---

## PANTALLA 3: Detalle de Empleado (Jetpack Compose)

### ⭐ COMPLETAMENTE EN COMPOSE ⭐

### Estructura:

```
┌──────────────────────────────────┐
│ [←] Detalle Empleado             │ ← TopBar (azul)
├──────────────────────────────────┤
│ Column (scrollable)              │
│                                  │
│   [FOTO EMPLEADO - 250dp]        │
│                                  │
│   Card {                         │
│     Juan Pérez López             │ ← Nombre bold 24sp
│     ────────────────             │
│     Row {                        │ ← Icono + sueldo
│       💰 2.500,00 €              │
│     }                            │
│   }                              │
│                                  │
│   Row {                          │ ← 2 botones
│     [MOSTRAR INFO] [ELIMINAR]    │
│   }                              │
└──────────────────────────────────┘
```

### Elementos obligatorios:
- **Scaffold** con TopBar
- **Column** scrollable
- **Row** para icono + sueldo
- **Row** para los 2 botones
- **Botón "MOSTRAR INFO":** Muestra Toast con ID y sueldo
- **Botón "ELIMINAR":** Elimina de BD y vuelve a lista

---

## BASE DE DATOS (SQLite)

### Tabla: empleados

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | INTEGER PRIMARY KEY AUTOINCREMENT | ID único |
| nombre | TEXT NOT NULL | Nombre |
| apellidos | TEXT NOT NULL | Apellidos |
| departamento | TEXT NOT NULL | Departamento |
| sueldo | REAL NOT NULL | Sueldo |
| foto_id | INTEGER NOT NULL | 1, 2 o 3 |

### Operaciones necesarias:
- `insertarEmpleado()`
- `obtenerTodosLosEmpleados()`
- `obtenerEmpleadoPorId()`
- `eliminarEmpleado()`

---

# 2. ESTRUCTURA DEL PROYECTO

## Archivos a crear:

```
app/src/main/
├── java/com/example/empleadosapp/
│   ├── MainActivity.kt (Pantalla 1 - Registro)
│   ├── ListaEmpleadosActivity.kt (Pantalla 2)
│   ├── DetalleEmpleadoActivity.kt (Pantalla 3 - Compose)
│   ├── EmpleadosAdapter.kt (Adapter del RecyclerView)
│   ├── DatabaseHelper.kt (BD SQLite)
│   └── Empleado.kt (Data class)
│
└── res/
    ├── layout/
    │   ├── activity_main.xml (Pantalla 1)
    │   ├── activity_lista_empleados.xml (Pantalla 2)
    │   └── item_empleado.xml (Item del RecyclerView)
    │
    ├── drawable/
    │   ├── foto_empleado_1.jpg
    │   ├── foto_empleado_2.jpg
    │   └── foto_empleado_3.jpg
    │
    └── values/
        └── arrays.xml (Arrays para Spinners)
```

---


## PASO 9: Añadir imágenes de ejemplo

Coloca 3 imágenes en `res/drawable/`:
- foto_empleado_1.jpg (o png)
- foto_empleado_2.jpg
- foto_empleado_3.jpg

Puedes usar placeholders o buscar imágenes libres.

---

# 4. CHECKLIST ANTES DE ENTREGAR

## View Binding
- [ ] View Binding activado en build.gradle.kts
- [ ] MainActivity usa View Binding (no findViewById)
- [ ] ListaEmpleadosActivity usa View Binding
- [ ] EmpleadosAdapter usa View Binding

## Base de Datos
- [ ] DatabaseHelper creado con KDoc
- [ ] Tabla empleados con todos los campos
- [ ] insertarEmpleado() funciona
- [ ] obtenerTodosLosEmpleados() funciona
- [ ] obtenerEmpleadoPorId() funciona
- [ ] eliminarEmpleado() funciona

## Layouts
- [ ] activity_main.xml usa LinearLayout Vertical
- [ ] activity_main.xml usa LinearLayout Horizontal para campos
- [ ] item_empleado.xml usa RelativeLayout
- [ ] item_empleado.xml usa CardView

## Spinners
- [ ] Spinner de departamentos funcional
- [ ] Spinner de fotos funcional
- [ ] Spinner muestra Toast al cambiar (listener)

## RecyclerView
- [ ] RecyclerView en ListaEmpleadosActivity
- [ ] Adapter creado correctamente
- [ ] Muestra todos los empleados
- [ ] Cards con toda la información

## Jetpack Compose
- [ ] DetalleEmpleadoActivity usa Compose
- [ ] Usa Scaffold con TopBar
- [ ] Usa Column scrollable
- [ ] Usa Row para icono + sueldo
- [ ] Usa Row para los 2 botones
- [ ] Botón "Mostrar Info" lanza Toast
- [ ] Botón "Eliminar" elimina de BD

## Intents
- [ ] MainActivity → ListaEmpleadosActivity
- [ ] ListaEmpleadosActivity → DetalleEmpleadoActivity
- [ ] DetalleEmpleadoActivity recibe datos correctamente

## Validaciones
- [ ] Valida campos vacíos
- [ ] Valida sueldo > 0
- [ ] Muestra Toast de confirmación

## Funcionalidad
- [ ] Registrar empleado funciona
- [ ] Ver lista funciona
- [ ] Ver detalle funciona
- [ ] Eliminar empleado funciona
- [ ] Botón volver funciona

---

# 5. CRITERIOS DE EVALUACIÓN

| Requisito | Puntos | Descripción |
|-----------|--------|-------------|
| View Binding | 1 | Usado en todas las Activities XML |
| Base de datos | 2 | CRUD completo con KDoc |
| RecyclerView | 2 | Con Cards en RelativeLayout |
| **Jetpack Compose** | **2.5** | Pantalla completa funcional |
| Spinners | 0.5 | Funcionales con listener |
| Validaciones | 0.5 | Campos y Toast |
| Intents | 1 | Navegación con datos |
| Listeners | 0.5 | Correctamente implementados |
| **TOTAL** | **10** | |

### Desglose Compose (2.5 puntos):
- Column correctamente: 0.6 pts
- Row (2 usos): 0.6 pts
- Scaffold con TopBar: 0.4 pts
- Navegación con Intent: 0.4 pts
- Botón Mostrar Info (Toast): 0.3 pts
- Botón Eliminar funcional: 0.2 pts

---

# 6. CONSEJOS FINALES

## Durante el desarrollo:
1. Haz commits frecuentes en Git
2. Prueba cada funcionalidad antes de continuar
3. Usa el Logcat para debugging
4. Verifica que View Binding esté correctamente configurado

## Errores comunes a evitar:
- No sincronizar Gradle después de cambios
- Olvidar registrar Activities en AndroidManifest
- No validar entrada de usuario
- Usar findViewById en lugar de View Binding
- No cerrar cursores de BD

## Para obtener la máxima nota:
- Código limpio y bien comentado
- KDoc en DatabaseHelper
- Validaciones completas
- Manejo de errores con Toast
- UI consistente y profesional

---

**¡Buena suerte con el simulacro!** 🚀