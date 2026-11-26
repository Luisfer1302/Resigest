# ResiGest — Cliente Android (Tablet)

Aplicación nativa Android desarrollada en **Kotlin** para la gestión y el registro asistencial en residencias de personas mayores. Forma parte del proyecto full-stack **ResiGest**, conectándose mediante API REST al backend en Node.js y MySQL ([ResiGest-backend](https://github.com/Luisfer1302/ResiGest-backend)).

## Funcionalidades principales
- **Autenticación JWT:** Inicio de sesión con validación de credenciales y envío de token en cabeceras HTTP.
- **Censo por plantas:** Vista dividida en dos columnas optimizada para tablet, con filtro por plantas (1 a 4) y ficha clínica con alertas visibles (alergias, dieta y riesgo de caídas).
- **Sábana horaria de medicación:** Consulta por fecha (`< Hoy >`) y firma reversible de tomas (`DES`, `COM`, `MER`, `CEN`, `NOC`).
- **Módulos de registro:** Formularios rápidos de eliminación/pañal, control de ingestas y líquidos, cuidados e higiene, y constantes vitales.
- **Cronograma clínico:** Historial cronológico unificado por residente con trazabilidad del profesional.
- **Modo Oscuro:** Soporte nativo para turnos de noche o entornos de baja luminosidad.

## Tecnologías utilizadas
- **Lenguaje:** Kotlin
- **Interfaz:** Android SDK, XML, ViewBinding, RecyclerView, TabLayout
- **Red y concurrencia:** Retrofit 2, GSON, Kotlin Coroutines

## Requisitos y ejecución
1. Tener instalado **Android Studio** (recomendado emulador **Pixel Tablet** en orientación horizontal).
2. Tener arrancado el servidor backend (`ResiGest-backend`) y la base de datos MySQL (`resigest_db`).
3. Clonar este repositorio y abrirlo en Android Studio:
   ```bash
   git clone [https://github.com/Luisfer1302/Resigest.git](https://github.com/Luisfer1302/Resigest.git)