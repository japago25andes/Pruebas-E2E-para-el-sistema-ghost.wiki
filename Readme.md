# Configuración de Entornos para Pruebas con Kraken

Este README proporcionará una guía paso a paso para configurar entornos de prueba con Kraken, un marco de prueba de extremo a extremo (E2E) para aplicaciones web y Android.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalados los siguientes elementos:

- **Node.js:** Asegúrate de tener Node.js instalado en tu máquina. Puedes descargarlo desde [nodejs.org](https://nodejs.org/).

- **Java:** Kraken utiliza Appium, que requiere Java. Asegúrate de tener Java instalado. Puedes descargarlo desde [java.com](https://www.java.com/).

- **Android SDK:** Kraken se utiliza para pruebas en dispositivos Android. Configura Android Studio y asegúrate de que las herramientas de línea de comandos, como `adb` y `aapt`, estén en tu `PATH`.

- **Appium:** Appium es necesario para la automatización de pruebas en dispositivos Android. Instala Appium utilizando el siguiente comando:

  ```bash
  npm install -g appium
  ```

## Configuración del Proyecto

1. **Inicialización de Proyecto:**
   Inicia un nuevo proyecto Node.js utilizando el siguiente comando en el directorio de tu elección:

   ```bash
   npm init -y
   ```

2. **Instalación de Kraken:**
   Instala el paquete Kraken en tu proyecto:

   ```bash
   npm install kraken-node --save
   ```

3. **Verificación de Prerrequisitos:**
   Kraken proporciona un comando para verificar si todas las configuraciones necesarias están instaladas correctamente:

   ```bash
   npx kraken-node doctor
   ```

   Asegúrate de solucionar cualquier problema que se detecte antes de continuar.

4. **Generación de Esqueleto de Cucumber:**
   Genera la estructura de carpetas y archivos para tus pruebas Cucumber:

   ```bash
   npx kraken-node gen
   ```

   Esto creará la siguiente estructura:

   ```
   features
   |_mobile
   | |_step_definitions
   | | |_step.js
   | |_support
   | | |_hooks.js
   | | |_support.js
   |_web
   | |_step_definitions
   | | |_step.js
   | |_support
   | | |_hooks.js
   | | |_support.js
   |_my_first.feature
   mobile.json
   ```

5. **Configuración de APK para Pruebas Móviles:**
   Si estás realizando pruebas móviles, debes especificar el archivo APK y la información asociada en `mobile.json`. Puedes configurar un solo archivo APK o múltiples archivos para ejecutar en diferentes dispositivos.

   Ejemplo de configuración para un solo archivo APK:

   ```json
   {
       "type": "singular",
       "apk_path": "<RUTA_DEL_APK>",
       "apk_package": "<PAQUETE_DEL_APK>",
       "apk_launch_activity": "<ACTIVIDAD_DE_INICIO_DEL_APK>"
   }
   ```

   Ejemplo de configuración para múltiples archivos APK:

   ```json
   {
       "type": "multiple",
       "@user1": {
         "apk_path": "<RUTA_DEL_APK>",
         "apk_package": "<PAQUETE_DEL_APK>",
         "apk_launch_activity": "<ACTIVIDAD_DE_INICIO_DEL_APK>"
       },
       "@user2": {
         "apk_path": "<RUTA_DEL_APK>",
         "apk_package": "<PAQUETE_DEL_APK>",
         "apk_launch_activity": "<ACTIVIDAD_DE_INICIO_DEL_APK>"
       }
   }
   ```

   Asegúrate de reemplazar `<RUTA_DEL_APK>`, `<PAQUETE_DEL_APK>`, y `<ACTIVIDAD_DE_INICIO_DEL_APK>` con los valores correctos.

6. **Ejecución de la Prueba:**
   Puedes ejecutar la prueba con el siguiente comando:

   ```bash
   npx kraken-node run
   ```

   Asegúrate de que la ejecución sea exitosa.

¡Listo! Has configurado con éxito tu entorno para pruebas con Kraken. Puedes personalizar las pruebas según las necesidades específicas de tu aplicación y agregar más características según sea necesario. ¡Buena suerte con tus pruebas E2E!

# Configuración de Entornos para Pruebas con Cypress

Este README proporcionará una guía paso a paso para configurar entornos de prueba con Cypress, un potente marco de prueba de extremo a extremo (E2E) para aplicaciones web.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalados los siguientes elementos:

- **Node.js:** Asegúrate de tener Node.js instalado en tu máquina. Puedes descargarlo desde [nodejs.org](https://nodejs.org/).

## Configuración del Proyecto

1. **Inicialización de Proyecto:**
   Inicia un nuevo proyecto Node.js utilizando el siguiente comando en el directorio de tu elección:

   ```bash
   npm init -y
   ```

2. **Instalación de Cypress:**
   Instala el paquete Cypress en tu proyecto:

   ```bash
   npm install cypress --save-dev
   ```

3. **Apertura del Panel de Cypress:**
   Cypress proporciona un panel de control para la configuración y ejecución de pruebas. Abre el panel ejecutando el siguiente comando:

   ```bash
   npx cypress open
   ```

   Esto abrirá la interfaz de usuario de Cypress y creará la estructura de carpetas necesaria.

4. **Configuración del Proyecto:**
   Cypress crea un archivo de configuración llamado `cypress.json`. Puedes personalizar la configuración según tus necesidades. Un ejemplo básico de configuración puede ser:

   ```json
   {
     "baseUrl": "https://www.example.com",
     "integrationFolder": "cypress/tests",
     "testFiles": "**/*.spec.js"
   }
   ```

   - `baseUrl`: La URL base de tu aplicación.
   - `integrationFolder`: La carpeta donde se almacenan tus pruebas.
   - `testFiles`: El patrón para los archivos de prueba.

5. **Ejecución de la Prueba:**
   Puedes ejecutar tus pruebas Cypress utilizando el siguiente comando:

   ```bash
   npx cypress run
   ```

   O, si prefieres ejecutar las pruebas en modo interactivo:

   ```bash
   npx cypress open
   ```

   Selecciona las pruebas que deseas ejecutar desde la interfaz de usuario de Cypress.

¡Listo! Has configurado con éxito tu entorno para pruebas con Cypress. Puedes personalizar las pruebas según las necesidades específicas de tu aplicación y agregar más características según sea necesario. ¡Buena suerte con tus pruebas E2E!