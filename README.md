# Explorador de países

App móvil hecha con Ionic y Angular para explorar los países del mundo. Permite ver la lista de países con su bandera y su capital, buscarlos por nombre, recorrerlos por continente, ver el detalle de cada uno y comparar dos países lado a lado.

## Integrante

- Lucia Magali Cardozo Aquino

## Fuente de datos

Los datos de los países están en un archivo JSON local: `src/assets/data/countries.json`. Proviene del proyecto de código abierto [mledoze/countries](https://github.com/mledoze/countries), que reúne información de unos 250 países (nombre, capital, región, superficie, idiomas, monedas, países limítrofes, entre otros).

La ruta del archivo está definida en `src/environments/environment.ts` y `src/environments/environment.prod.ts` (propiedad `countriesUrl`), y un servicio (`src/app/services/countries.ts`) se encarga de leerlo.

Las imágenes de las banderas se cargan desde [flagcdn.com](https://flagcdn.com), por lo que se necesita conexión a internet para verlas.

## Funcionalidades

- **Países:** lista completa con bandera, nombre y capital, y un buscador por nombre. Muestra un indicador de carga y un mensaje de error si falla la lectura de los datos.
- **Regiones:** botones para elegir el continente (África, América, Asia, Europa u Oceanía), contador de países de la región y lista de sus países. Al tocar un país se abre una ventana con su información detallada.
- **Comparar:** dos desplegables para elegir países y una tarjeta con dos columnas que muestra, lado a lado, capital, región, superficie, idiomas, monedas, países limítrofes y si tiene salida al mar.

## Componentes de Ionic utilizados

`ion-list`, `ion-item`, `ion-avatar`, `ion-searchbar`, `ion-spinner`, `ion-segment`, `ion-badge`, `ion-modal`, `ion-select` e `ion-card`.

## Tecnologías

- Ionic
- Angular (NgModules)
- TypeScript
- Capacitor (para generar la app de Android)

## Cómo ejecutarlo

Requisitos: tener instalados [Node.js](https://nodejs.org) (versión LTS) y [Git](https://git-scm.com).

```bash
npm install -g @ionic/cli
git clone https://github.com/luciacardozo472/explorador-paises-final.git
cd explorador-paises-final
npm install
ionic serve
```

La app se abre en el navegador, normalmente en `http://localhost:8100`.

## Capturas de pantalla

### Países
![Pestaña Países](capturas/paises.png)

### Regiones
![Pestaña Regiones](capturas/regiones.png)

### Comparar
![Pestaña Comparar](capturas/comparar.png)

## Capturas en Android

La app instalada en un celular Android a partir del APK de debug.

### Países
![Países en Android](capturas/android-paises.jpeg)

### Regiones
![Regiones en Android](capturas/android-regiones.jpeg)

### Comparar
![Comparar en Android](capturas/android-comparar.jpeg)