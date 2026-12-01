# Uso de Inteligencia Artificial en el Proyecto

## 1. Herramienta utilizada

- **Claude (Anthropic):** utilizado como herramienta de apoyo durante el desarrollo del proyecto para realizar consultas técnicas, obtener explicaciones, generar algunos fragmentos de código y resolver problemas encontrados durante la implementación.

## 2. Uso de la IA durante el desarrollo

### 2.1. Configuración del entorno
- Solicité orientación paso a paso para instalar y configurar las herramientas necesarias: Node.js, Git, Visual Studio Code e Ionic.
- Recibí explicaciones sobre la creación del proyecto y los comandos necesarios para iniciar el desarrollo.

### 2.2. Conexión con la API y servicio de países
- Consulté cómo configurar la URL de la API (`countriesUrl`) en los archivos `environment.ts` y `environment.prod.ts`.
- Claude proporcionó ejemplos de código para implementar `provideHttpClient()` y desarrollar el servicio `countries.ts` utilizando `HttpClient`.
- Durante la implementación, se identificó un problema con el decorador `@Service()`. Claude explicó la diferencia y proporcionó la corrección utilizando `@Injectable({ providedIn: 'root' })`, permitiendo la inyección de dependencias mediante el constructor.

### 2.3. Desarrollo de la pestaña Países
- Solicité ejemplos de implementación para mostrar la lista de países en `tab1.page.ts` y `tab1.page.html`.
- Recibí orientación para incorporar un indicador de carga (*spinner*) y mensajes de error.
- Consulté cómo actualizar la vista mediante `ChangeDetectorRef` y `markForCheck()`, debido al funcionamiento de Angular sin Zone.js en la configuración utilizada.
- También solicité ayuda para solucionar problemas visuales relacionados con el encabezado y la barra de desplazamiento.
- Recibí ejemplos para mostrar las banderas utilizando imágenes de FlagCDN e `ion-avatar`.

### 2.4. Desarrollo de la pestaña Regiones
- Solicité orientación para implementar el filtrado de países por región utilizando `ion-segment`.
- Claude proporcionó ejemplos para incorporar un contador de países mediante `ion-badge`.
- Consulté cómo mostrar los detalles de cada país mediante `ion-modal`.
- Se revisó la estructura de los datos disponibles y se identificó que la API no proporcionaba información sobre población. Por este motivo, se utilizaron otros criterios para comparar los países: capital, superficie, idiomas, monedas, países limítrofes y salida al mar.
- Solicité sugerencias para mejorar la presentación visual de esta sección, incluyendo encabezados, pestañas redondeadas, contadores y listas de países.

### 2.5. Desarrollo de la pestaña Comparar
- Solicité explicaciones y ejemplos para implementar la comparación entre dos países.
- Recibí orientación sobre el uso de `ion-select` para seleccionar los países y `ion-card` para mostrar sus respectivos datos.
- También solicité sugerencias para organizar las tarjetas en dos columnas y facilitar la comparación visual.

### 2.6. Preparación para Android
- Solicité orientación para preparar la aplicación para dispositivos Android.
- Recibí indicaciones sobre los comandos necesarios para compilar el proyecto y configurar Capacitor:
  - `ionic build`
  - `ionic capacitor add android`

## 3. Actividades realizadas por mí

Durante el desarrollo participé directamente en la implementación, configuración, personalización y verificación de las funcionalidades de la aplicación.

### 3.1. Configuración e integración
- Instalé y configuré las herramientas necesarias para trabajar con Ionic y Angular.
- Creé el proyecto y preparé el entorno de desarrollo.
- Incorporé la URL de la API en los archivos de configuración del entorno.
- Escribí y adapté los fragmentos de código proporcionados durante las consultas técnicas.
- Integré los componentes y archivos necesarios para el funcionamiento de la aplicación.
- Guardé los cambios y comprobé que el proyecto compilara correctamente.

### 3.2. Decisiones y funcionalidades
- Definí los nombres de las tres pestañas: Países, Regiones y Comparar.
- Seleccioné los íconos correspondientes: `earth-outline`, `map-outline` y `git-compare-outline`.
- Corregí el nombre de la pestaña Países para incluir la tilde.
- Propuse la incorporación de un buscador en la pestaña Países.
- Implementé la visualización de banderas utilizando `ion-avatar` e imágenes de FlagCDN.
- Participé en las decisiones sobre la organización y presentación de la información de los países.
- Solicité mejoras visuales y adapté el diseño de las pestañas Regiones y Comparar.

### 3.3. Pruebas y corrección de errores
- Probé la carga de países y revisé la consola del navegador para identificar posibles errores.
- Detecté que la lista de países se repetía y compartí el código para encontrar y corregir el problema.
- Identifiqué que la barra de desplazamiento quedaba tapada por el encabezado y apliqué la solución correspondiente.
- Probé las diferentes regiones y comprobé que los países mostrados y sus respectivos contadores cambiaran correctamente.
- Probé la comparación utilizando distintos pares de países y verifiqué que las tarjetas mostraran los datos correspondientes.
- Detecté que las flechas de los países no realizaban ninguna acción y solicité que permitieran abrir la ventana de detalles.
- Revisé el funcionamiento de la ventana modal y solicité reducir el tamaño de las banderas para mejorar su presentación.
- Recuperé un archivo HTML utilizando `git restore` después de reemplazar accidentalmente el contenido de la pestaña Comparar.
- Realicé ajustes en la interfaz y comprobé visualmente los resultados después de cada modificación.

### 3.4. Documentación y compilación
- Realicé las capturas de pantalla de las tres pestañas y las incorporé al archivo README.
- Ejecuté `npm run build` para verificar que el proyecto compilara sin errores.
- Preparé el proyecto para Android y participé en el proceso de generación del APK.
- Probé la aplicación instalada en mi teléfono Xiaomi y comprobé que sus funcionalidades principales funcionaran correctamente.

## 4. Forma de utilización de la IA

Claude fue utilizado como herramienta de consulta y asistencia técnica durante distintas etapas del proyecto.

El trabajo se desarrolló mediante un proceso de consultas, implementación y verificación. Cuando surgían dudas o errores, solicitaba explicaciones o posibles soluciones a la IA. Posteriormente, escribía o integraba los cambios en el proyecto, realizaba las pruebas correspondientes y verificaba su funcionamiento.

Las decisiones sobre las funcionalidades, la organización de las pestañas, la incorporación del buscador, los ajustes visuales y las pruebas fueron parte de mi trabajo durante el desarrollo.

La IA proporcionó ejemplos y orientación técnica en determinadas implementaciones, mientras que la configuración, integración, adaptación del código, detección de problemas y comprobación del funcionamiento fueron realizadas durante mi trabajo práctico.