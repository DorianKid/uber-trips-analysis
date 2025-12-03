# 🚗 Sistema de Análisis de Ganancias Uber

Sistema completo para **descargar, extraer y analizar** tus datos de viajes como conductor de Uber, creando estadísticas y visualizaciones para optimizar tus ganancias.

---

## 📋 ¿Qué hace este sistema?

1. **Descarga automática** de todos tus recibos de viaje desde la web de Uber
2. **Extrae datos** de cada viaje (fecha, hora, ganancias, comisiones, ubicaciones, etc.)
3. **Genera estadísticas** detalladas (mejores días, horarios, tipos de viaje)
4. **Crea gráficos** visuales para analizar tendencias
5. **Exporta a Excel/CSV** para análisis adicionales

---

## 🛠️ Instalación

### Paso 1: Requisitos
- **Python 3.7+** ([Descargar aquí](https://www.python.org/downloads/))
- Navegador **Google Chrome** actualizado

### Paso 2: Instalar dependencias

Abre una terminal/consola y ejecuta:

```bash
pip install selenium webdriver-manager beautifulsoup4 pandas matplotlib seaborn openpyxl
```

### Paso 3: Descargar los scripts

Guarda todos los scripts `.py` que te proporcioné en una carpeta, por ejemplo:
```
C:/UberAnalytics/
├── uber_complete_system.py       (SCRIPT PRINCIPAL)
├── uber_trip_extractor.py
├── uber_selenium_scraper.py
└── uber_analytics.py
```

---

## 🚀 Uso Rápido (3 Pasos)

### **Opción A: Modo Automático (Recomendado)**

Ejecuta el script principal:

```bash
python uber_complete_system.py
```

Sigue el menú interactivo:
1. Selecciona opción **4** (Proceso completo)
2. Inicia sesión en Uber cuando se abra el navegador
3. Espera a que se descarguen todos los viajes
4. ¡Listo! Tendrás tu CSV, Excel y gráficos

### **Opción B: Paso por Paso**

#### **1. Descargar viajes desde la web**

```bash
python uber_complete_system.py
```

Selecciona opción **1**:
- Se abrirá Chrome
- Inicia sesión en Uber manualmente
- Navega a "Viajes" o "Ganancias"
- Presiona ENTER en la consola
- El script descargará todos los HTMLs

**Resultado:** Carpeta `uber_viajes_html/` con todos tus recibos

#### **2. Extraer datos de los HTMLs**

En el mismo menú, selecciona opción **2**:
- Especifica la carpeta con los HTMLs (o usa default)
- El script extraerá todos los datos

**Resultado:** 
- `uber_viajes.csv` - Datos en CSV
- `uber_viajes.xlsx` - Datos en Excel

#### **3. Analizar datos**

Selecciona opción **3**:
- Especifica el archivo CSV
- Revisa las estadísticas
- Genera gráficos (opcional)

**Resultado:**
- Estadísticas en consola
- Carpeta `graficos_uber/` con visualizaciones

---

## 📊 Datos Extraídos

Cada viaje incluye:

| Campo | Descripción | Ejemplo |
|-------|-------------|---------|
| `tipo_viaje` | Categoría del servicio | UberX, Uber Premium |
| `fecha` | Fecha del viaje | 02/12/2025 |
| `hora_inicio` | Hora de inicio | 5:10 |
| `duracion` | Tiempo del viaje | 15 min |
| `distancia` | Kilómetros recorridos | 8.5 km |
| `origen` | Dirección de origen | Av. Malecón, Tonalá |
| `destino` | Dirección de destino | Centro, Guadalajara |
| `ganancia_total` | Tu ganancia | 72.12 MXN |
| `pago_bruto` | Pago antes de impuestos | 81.48 MXN |
| `impuestos` | Impuestos deducidos | -9.36 MXN |
| `pago_total_usuario` | Lo que pagó el pasajero | 97.00 MXN |
| `comision_uber` | Comisión de Uber | 15.52 MXN |
| `porcentaje_comision` | % que se lleva Uber | 16% |
| `puntos_ganados` | Puntos de recompensa | 5 |

---

## 📈 Análisis Disponibles

### 1. **Resumen General**
- Total de viajes
- Ganancias totales, promedio, máxima, mínima
- Comisiones pagadas a Uber
- Impuestos totales

### 2. **Análisis por Día de la Semana**
- ¿Qué día ganas más?
- Promedio por día
- Número de viajes por día

### 3. **Análisis por Franja Horaria**
- Mañana (5-12h)
- Tarde (12-18h)
- Noche (18-22h)
- Madrugada (22-5h)

### 4. **Análisis por Tipo de Viaje**
- UberX vs Uber Premium vs otros
- Ganancias promedio por tipo
- Frecuencia de cada tipo

### 5. **Tendencias Temporales**
- Evolución de ganancias en el tiempo
- Días más productivos
- Patrones semanales/mensuales

### 6. **Recomendaciones Automáticas**
- Mejores días para trabajar
- Horarios más rentables
- Tipos de viaje a priorizar

---

## 📸 Gráficos Generados

El sistema crea automáticamente:

1. **`ganancias_por_dia.png`** - Barras con ganancias por día de semana
2. **`ganancias_por_hora.png`** - Ganancias por franja horaria
3. **`tendencia_ganancias.png`** - Línea temporal de ganancias
4. **`distribucion_ganancias.png`** - Histograma de ganancias

---

## 💡 Tips para Maximizar Ganancias

Basado en los análisis del sistema:

### 1. **Identifica patrones**
```python
# Ejemplo de análisis
analytics = UberAnalytics(csv_file="uber_viajes.csv")
analytics.analisis_por_dia_semana()
# Resultado: "Viernes genera 30% más que Lunes"
```

### 2. **Optimiza horarios**
- Trabaja en las franjas horarias más rentables
- Evita horas de baja demanda

### 3. **Prioriza tipos de viaje**
- Si Uber Premium paga más, actívalo cuando disponible
- Compara ganancia/hora entre tipos

### 4. **Compara periodos**
```python
# Descargar datos cada mes
# Comparar: ¿Este mes fue mejor que el anterior?
```

### 5. **Establece metas**
```python
promedio_diario = df['ganancia_total'].mean()
meta_diaria = promedio_diario * 1.2  # 20% más
print(f"Meta diaria: ${meta_diaria:.2f} MXN")
```

---

## 🔧 Uso Avanzado

### Ejecutar scripts individuales

#### Solo extraer datos de HTMLs ya descargados:
```python
from uber_trip_extractor import UberTripExtractor

extractor = UberTripExtractor()
extractor.process_multiple_files("uber_viajes_html")
extractor.save_to_csv("mis_viajes.csv")
extractor.save_to_excel("mis_viajes.xlsx")
```

#### Solo análisis de un CSV existente:
```python
from uber_analytics import UberAnalytics

analytics = UberAnalytics(csv_file="uber_viajes.csv")
analytics.resumen_general()
analytics.analisis_por_dia_semana()
analytics.recomendaciones()
analytics.crear_visualizaciones("mis_graficos")
```

#### Solo descargar con Selenium:
```python
from uber_selenium_scraper import UberSeleniumScraper

scraper = UberSeleniumScraper()
scraper.login()  # Inicio manual
scraper.navigate_to_trips()
scraper.download_all_trips(max_trips=50)
scraper.close()
```

---

## 📂 Estructura de Archivos

Después de ejecutar el sistema:

```
📁 UberAnalytics/
├── 📄 uber_complete_system.py
├── 📄 uber_trip_extractor.py
├── 📄 uber_selenium_scraper.py
├── 📄 uber_analytics.py
│
├── 📁 uber_viajes_html/          ← HTMLs descargados
│   ├── viaje_44dce74c.html
│   ├── viaje_12345678.html
│   └── ...
│
├── 📄 uber_viajes.csv             ← Datos extraídos (CSV)
├── 📄 uber_viajes.xlsx            ← Datos extraídos (Excel)
│
├── 📁 graficos_uber/              ← Gráficos generados
│   ├── ganancias_dia.png
│   ├── distribucion.png
│   └── tendencia_ganancias.png
│
└── 📄 reporte_uber.txt            ← Reporte completo (opcional)
```

---

## 🐛 Solución de Problemas

### Error: "selenium no instalado"
```bash
pip install selenium webdriver-manager
```

### Error: "chromedriver no encontrado"
El sistema instala automáticamente el driver correcto. Si falla:
```bash
pip install --upgrade webdriver-manager
```

### Error: "No se encontraron viajes"
- Asegúrate de estar en la sección correcta de Uber
- Verifica que has hecho scroll suficientes veces
- Algunos viajes pueden estar en pestañas diferentes

### Error: "No se pueden extraer datos"
- Verifica que los archivos HTML sean de viajes de Uber
- Uber puede cambiar el formato de su sitio (avísame si pasa)

### Los gráficos no se muestran
```bash
pip install --upgrade matplotlib
```

---

## 🔄 Mantenimiento y Actualizaciones

### Actualizar datos regularmente

**Opción 1: Manual**
- Ejecuta el sistema cada semana/mes
- Descarga solo los viajes nuevos

**Opción 2: Automatizado** (Avanzado)
```python
# Crear un script que ejecute automáticamente
import schedule
import time

def actualizar_datos():
    # Tu código de descarga y análisis
    pass

schedule.every().monday.at("09:00").do(actualizar_datos)

while True:
    schedule.run_pending()
    time.sleep(3600)
```

---

## 📞 Soporte

Si encuentras errores o el sistema deja de funcionar:

1. **Verifica que Uber no haya cambiado su sitio web**
   - Las páginas web cambian frecuentemente
   
2. **Actualiza las dependencias**
   ```bash
   pip install --upgrade selenium beautifulsoup4 pandas
   ```

3. **Revisa los logs de error**
   - El sistema muestra mensajes detallados de errores

---

## 📝 Notas Importantes

⚠️ **Privacidad y Seguridad:**
- Todos los datos se guardan **localmente** en tu computadora
- **No** se envían a ningún servidor externo
- Tu contraseña de Uber **nunca** se almacena en el código
- Mantén tus archivos CSV/Excel seguros (contienen datos sensibles)

⚠️ **Términos de Uso de Uber:**
- Este sistema es para **uso personal** y análisis de **tus propios datos**
- No lo uses para acceder a datos de otros conductores
- Respeta los términos de servicio de Uber

⚠️ **Limitaciones:**
- Solo funciona con cuentas de **conductor** (no pasajero)
- Requiere acceso a la web de Uber (no funciona con la app móvil)
- Uber puede cambiar su sitio, requiriendo actualizaciones del código

---

## 🎯 Próximos Pasos

Una vez que tengas tus datos:

1. **Establece metas de ganancias**
2. **Identifica tus mejores estrategias**
3. **Compara mes a mes**
4. **Optimiza tu tiempo de trabajo**
5. **Maximiza tus ganancias**

---

## 📊 Ejemplo de Reporte

```
============================================================
📊 RESUMEN GENERAL DE GANANCIAS
============================================================
Total Viajes: 127
Periodo: 01/11/2024 - 30/11/2024
Ganancia Total: $9,154.32 MXN
Ganancia Promedio: $72.08 MXN
Ganancia Máxima: $245.50 MXN
Ganancia Mínima: $18.00 MXN
Comisión Uber Total: $1,832.86 MXN (20%)

============================================================
📅 ANÁLISIS POR DÍA DE LA SEMANA
============================================================
            count      sum     mean
Friday         25  2,180.50  87.22
Saturday       23  2,045.30  88.92
Sunday         18  1,425.60  79.20
Thursday       19  1,380.25  72.64
Wednesday      16  1,120.40  70.03
Tuesday        14    892.15  63.73
Monday         12    810.12  67.51

🏆 Mejor día: Saturday ($2,045.30 MXN)

============================================================
💡 RECOMENDACIONES
============================================================
1. 📅 Trabaja más los Saturdays (mejor promedio)
2. ⏰ Enfócate en trabajar durante: Noche (18-22)
3. 🚗 Prioriza viajes tipo: Uber Premium
```

---

## 🚀 ¡Empieza Ahora!

```bash
# 1. Instalar dependencias
pip install selenium webdriver-manager beautifulsoup4 pandas matplotlib seaborn openpyxl

# 2. Ejecutar sistema
python uber_complete_system.py

# 3. Seleccionar opción 4 (Proceso completo)

# 4. ¡Analizar tus ganancias!
```

---

**¡Buena suerte con tus viajes y que aumenten tus ganancias! 🚗💰**
