# Sistema Experto Automotriz

Aplicación web de diagnóstico automotriz basada en un sistema experto desarrollado con **SWI-Prolog** y **Flask**. Permite identificar posibles fallas mecánicas y eléctricas a partir de los síntomas observados o percibidos en el vehículo, evaluando su nivel de riesgo y ofreciendo recomendaciones de acción.

## Características principales

- **Cobertura de 7 sistemas automotrices:**
  1. Sistema de Enfriamiento y Sellado de Culata (`enfriamiento`)
  2. Sistema de Lubricación Interna del Motor (`lubricacion`)
  3. Sistema de Inyección y Mezcla de Combustible (`alimentacion_combustible`)
  4. Sistema de Encendido, Carga y Arranque Eléctrico (`encendido_electrico`)
  5. Sistema de Frenado Hidráulico y Fricción (`frenos`)
  6. Sistema de Dirección, Suspensión y Rodamiento (`direccion_suspension`)
  7. Sistema de Transmisión y Embrague Clutch (`transmision_embrague`)
- **Motor de inferencia híbrido en Prolog (`logica.pl`):**
  - **Diagnóstico específico (determinista):** evalúa 15 reglas exactas (`diagnostico/3`) para combinaciones concretas de síntomas.
  - **Diagnóstico por evidencia (probabilístico):** cuando no hay coincidencia exacta, pondera la evidencia de cada síntoma (`evidencia/3`) y ordena las causas probables por porcentaje de mayor a menor.
- **Evaluación de riesgo y recomendaciones:** clasifica la gravedad del problema en `RIESGO CRÍTICO`, `RIESGO MODERADO` o `RIESGO LEVE`, acompañada de una explicación técnica y pasos sugeridos.
- **Interfaz web interactiva:** acordeón dinámico organizado por sistema, panel lateral con el conteo y resumen de síntomas seleccionados y tarjetas detalladas de diagnóstico.

## Tecnologías utilizadas

| Capa | Tecnologías |
| :--- | :--- |
| **Motor lógico** | SWI-Prolog (`logica.pl`) |
| **Backend** | Python 3.10, Flask 3.0.2, `pyswip`, Gunicorn 21.2.0 |
| **Frontend** | HTML5, JavaScript (ES6), Bootstrap 5.3.3 (Bootswatch Flatly) |
| **Contenedores** | Docker (`python:3.10-slim` + `swi-prolog`) |

## Estructura del proyecto

```text
Sistema-experto-automotriz/
├── static/
│   └── script.js          # Consumo de la API y renderizado dinámico del diagnóstico
├── templates/
│   └── index.html         # Interfaz web principal
├── app.py                 # Servidor Flask y puente con SWI-Prolog mediante pyswip
├── logica.pl              # Base de conocimientos, hechos y reglas de inferencia
├── requirements.txt       # Dependencias de Python
├── Dockerfile             # Configuración de imagen Docker para producción
└── README.md              # Documentación del proyecto
```

## Requisitos previos

### Ejecución local
- **Python 3.10** o superior.
- **[SWI-Prolog](https://www.google.com/search?q=https%3A%2F%2Fwww.swi-prolog.org%2F)** instalado y disponible en el `PATH` del sistema (requerido por `pyswip`).

### Ejecución con Docker
- **Docker** instalado en el equipo.

## Instalación y uso

### Opción 1: Ejecución local

1. Clona el repositorio e ingresa al directorio del proyecto:
   ```bash
   git clone https://github.com/sntimr/Sistema-experto-automotriz.git
   cd Sistema-experto-automotriz
   ```

2. Crea y activa un entorno virtual (recomendado):
   ```bash
   python -m venv venv
   source venv/bin/activate   # En Windows: venv\Scripts\activate
   ```

3. Instala las dependencias de Python:
   ```bash
   pip install -r requirements.txt
   ```

4. Inicia el servidor:
   ```bash
   gunicorn --bind 0.0.0.0:5000 app:app --workers 1 --timeout 120
   ```
   *(Para desarrollo local también puedes ejecutar `python app.py`).*

5. Abre `http://localhost:5000` en tu navegador.

### Opción 2: Ejecución con Docker

1. Construye la imagen:
   ```bash
   docker build -t sistema-experto-automotriz .
   ```

2. Ejecuta el contenedor exponiendo el puerto `5000`:
   ```bash
   docker run -p 5000:5000 sistema-experto-automotriz
   ```

3. Abre `http://localhost:5000` en tu navegador.

## Endpoints de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/` | Renderiza la interfaz web principal (`templates/index.html`). |
| `GET` | `/api/sintomas` | Consulta en Prolog los sistemas y sus síntomas (`observacion/3` y `sensacion/3`) en formato JSON. |
| `POST` | `/api/diagnosticar` | Recibe una lista de síntomas y devuelve el diagnóstico, nivel de riesgo, explicación y recomendaciones. |

### Ejemplo de petición a `POST /api/diagnosticar`

```json
{
  "sintomas": ["humo_blanco_espeso", "perdida_refrigerante"]
}
```

Si los síntomas enviados no permiten emitir un resultado concluyente, el servidor responde con `"Sin diagnóstico concluyente"`.

## Autores

- [@sntimr](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fsntimr)
- [@70skain](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2F70skain)
