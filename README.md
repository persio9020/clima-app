# ClimaApp 🌤️

Aplicación móvil desarrollada con **Ionic, Angular y Capacitor** que permite consultar las condiciones meteorológicas actuales de Bogotá, Colombia, mediante el consumo de un servicio web REST de **Open-Meteo**.

## 📋 Descripción del proyecto

ClimaApp fue desarrollada como solución al ejercicio de integración con servicios web REST. La aplicación realiza una petición HTTP a un servicio meteorológico externo, procesa la respuesta JSON y presenta la información de manera sencilla e intuitiva.

La consulta se realiza al presionar el botón **«Leer REST»**.

## ✨ Funcionalidades

- Consulta del estado actual del tiempo en Bogotá, Colombia.
- Visualización de la temperatura en grados Celsius.
- Visualización de la humedad relativa.
- Visualización de la velocidad del viento.
- Presentación de la condición meteorológica.
- Visualización de la fecha y hora de actualización.
- Indicador visual durante la consulta.
- Manejo de errores cuando no es posible establecer comunicación con el servicio.
- Interfaz adaptable a dispositivos móviles.

## 🛠️ Tecnologías utilizadas

| Tecnología | Utilización |
|---|---|
| Ionic | Componentes e interfaz móvil. |
| Angular | Desarrollo de la aplicación y lógica de negocio. |
| TypeScript | Lenguaje de programación. |
| Capacitor | Integración con la plataforma Android. |
| SCSS | Estilos y presentación visual. |
| RxJS | Procesamiento de operaciones asíncronas. |
| HttpClient | Consumo del servicio REST. |
| Open-Meteo | Proveedor de información meteorológica. |
| Android Studio | Compilación y ejecución de la aplicación Android. |

## 🌐 Servicio web REST

Para obtener la información meteorológica se utiliza la API de Open-Meteo.

**Endpoint:**

```text
https://api.open-meteo.com/v1/forecast
```

La aplicación consulta las condiciones meteorológicas actuales utilizando los siguientes parámetros:

| Parámetro | Descripción |
|---|---|
| latitude | Latitud de Bogotá: `4.711`. |
| longitude | Longitud de Bogotá: `-74.0721`. |
| current | Variables meteorológicas solicitadas. |
| timezone | Zona horaria automática según la ubicación. |

Las variables meteorológicas consultadas son:

- `temperature_2m`: temperatura a dos metros de altura.
- `relative_humidity_2m`: humedad relativa.
- `weather_code`: código de la condición meteorológica.
- `wind_speed_10m`: velocidad del viento a diez metros de altura.

**Ejemplo de solicitud:**

```text
https://api.open-meteo.com/v1/forecast?latitude=4.711&longitude=-74.0721&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m&timezone=auto
```

La respuesta del servicio se recibe en formato JSON y posteriormente se transforma para utilizarla dentro de la aplicación.

No se requiere una API Key para realizar esta consulta.

## 🏗️ Estructura del proyecto

La aplicación está organizada para separar la presentación, los modelos de datos y el acceso al servicio externo.

```text
clima-app/
│
├── android/
│   └── Proyecto nativo Android generado con Capacitor.
│
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   └── services/
│   │   │       └── clima.service.ts
│   │   │
│   │   ├── home/
│   │   │   ├── home.page.html
│   │   │   ├── home.page.scss
│   │   │   └── home.page.ts
│   │   │
│   │   ├── models/
│   │   │   └── clima.model.ts
│   │   │
│   │   ├── app.component.ts
│   │   └── app.routes.ts
│   │
│   ├── theme/
│   ├── global.scss
│   └── main.ts
│
├── capacitor.config.ts
├── angular.json
├── package.json
└── README.md
```

### Componentes principales

**ClimaService (`src/app/core/services/clima.service.ts`)**

Es el servicio responsable de realizar las solicitudes HTTP a Open-Meteo. Construye los parámetros de consulta, consume el endpoint REST y transforma la respuesta recibida.

**Clima (`src/app/models/clima.model.ts`)**

Define la estructura de datos que utiliza la aplicación para representar la información meteorológica.

**HomePage (`src/app/home/`)**

Contiene la interfaz principal y la lógica para ejecutar la consulta, controlar el estado de carga, presentar los resultados y manejar los posibles errores.

## ⚙️ Requisitos previos

Para instalar y ejecutar el proyecto se requiere:

- Node.js y npm.
- Ionic CLI.
- Android Studio.
- Android SDK.
- JDK compatible con la configuración de Gradle del proyecto.
- Conexión a Internet para consultar el servicio meteorológico.

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/persio9020/clima-app.git
```

### 2. Ingresar al proyecto

```bash
cd clima-app
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Ejecutar en el navegador

```bash
ionic serve
```

La aplicación se abrirá en el navegador para realizar pruebas de funcionamiento.

## 📱 Ejecución en Android

El proyecto incluye la plataforma Android generada mediante Capacitor.

### 1. Compilar la aplicación web

```bash
ionic build
```

### 2. Sincronizar los archivos con Android

```bash
npx cap sync android
```

### 3. Abrir el proyecto en Android Studio

```bash
npx cap open android
```

### 4. Ejecutar la aplicación

Desde Android Studio:

1. Esperar a que finalice la sincronización de Gradle.
2. Seleccionar un emulador o conectar un dispositivo Android.
3. Presionar el botón **Run (▶)**.
4. Esperar a que la aplicación se instale y se ejecute.

## 🔄 Flujo de funcionamiento

1. El usuario abre ClimaApp.
2. Presiona el botón «Leer REST».
3. La aplicación invoca el método `leerClima()` de la pantalla principal.
4. Se llama al método `obtenerClima()` de `ClimaService`.
5. El servicio construye los parámetros y realiza la petición HTTP GET a Open-Meteo.
6. Se recibe la respuesta JSON.
7. Los datos se transforman al modelo `Clima`.
8. La pantalla actualiza la información meteorológica.
9. Si ocurre un error, se presenta un mensaje informativo al usuario.

## 🧪 Consideraciones de funcionamiento

- Se requiere conexión a Internet para consultar la información meteorológica.
- La ubicación configurada inicialmente corresponde a Bogotá, Colombia.
- La información presentada depende de la disponibilidad y respuesta del servicio Open-Meteo.
- La consulta se realiza cuando el usuario presiona el botón «Leer REST».

## 📚 Referencias

- [Open-Meteo – Documentación oficial de la API](https://open-meteo.com/en/docs)
- [Ionic Framework](https://ionicframework.com/docs)
- [Angular](https://angular.dev/)
- [Capacitor](https://capacitorjs.com/docs)

## 👨‍💻 Repositorio

**GitHub:** https://github.com/persio9020/clima-app

---

**ClimaApp** – Aplicación móvil para consulta meteorológica mediante integración con un servicio web REST.
