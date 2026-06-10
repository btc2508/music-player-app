# 🔧 Guía de Configuración para Android

Una guía paso a paso para configurar el entorno de desarrollo y ejecutar la aplicación en Android.

## Requisitos del Sistema

- **Windows, macOS o Linux**
- **Node.js**: v14 o superior
- **npm**: v6 o superior
- **Git**: Para clonar el repositorio
- **Android Studio**: Descarga desde [developer.android.com/studio](https://developer.android.com/studio)
- **Java Development Kit (JDK)**: v11 o superior
- **Android Emulator** o dispositivo Android conectado

## Paso 1: Instalar Node.js

### Windows o macOS

1. Ve a [nodejs.org](https://nodejs.org)
2. Descarga la versión **LTS** (Recomendado)
3. Ejecuta el instalador y sigue las instrucciones
4. Verifica la instalación:

```bash
node --version
npm --version
```

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install nodejs npm
```

## Paso 2: Instalar React Native CLI

```bash
npm install -g react-native-cli
```

Verifica:

```bash
react-native --version
```

## Paso 3: Configurar Android Studio

### 3.1 Descargar e Instalar

1. Ve a [developer.android.com/studio](https://developer.android.com/studio)
2. Descarga Android Studio
3. Ejecuta el instalador
4. En la pantalla de instalación, selecciona:
   - ✅ Android SDK
   - ✅ Android SDK Platform
   - ✅ Android Emulator
   - ✅ Google Play services

### 3.2 Configurar Variables de Entorno

#### **En Windows:**

1. Presiona `Win + X` y selecciona "Panel de Control"
2. Ve a "Sistema y Seguridad" > "Sistema"
3. Haz clic en "Configuración avanzada del sistema"
4. Haz clic en "Variables de entorno"
5. Bajo "Variables del sistema", haz clic en "Nueva"
6. Añade:
   - **Variable**: `ANDROID_HOME`
   - **Valor**: `C:\Users\TuUsuario\AppData\Local\Android\Sdk`

7. Edita la variable `Path` y añade:
   - `%ANDROID_HOME%\platform-tools`
   - `%ANDROID_HOME%\tools`
   - `%ANDROID_HOME%\tools\bin`

8. Haz clic en "Aceptar" y reinicia la terminal

#### **En macOS/Linux:**

Abre tu terminal y edita `~/.bash_profile` o `~/.zshrc`:

```bash
nano ~/.bash_profile
# o
nano ~/.zshrc
```

Añade estas líneas al final:

```bash
export ANDROID_HOME=$HOME/Library/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Guarda con `Ctrl + O`, Enter, `Ctrl + X`

Luego ejecuta:

```bash
source ~/.bash_profile
# o
source ~/.zshrc
```

Verifica que se configuró correctamente:

```bash
echo $ANDROID_HOME
```

### 3.3 Crear un Emulador Android

1. Abre **Android Studio**
2. Ve a **Device Manager** (o Tools > Device Manager)
3. Haz clic en **Create Virtual Device**
4. Selecciona un dispositivo (recomendado: **Pixel 6**)
5. Selecciona un API Level (recomendado: **API 32 o superior**)
6. Haz clic en **Finish**

### 3.4 Iniciar el Emulador

Opción 1: Desde Android Studio
- Abre Device Manager
- Presiona el botón "Play" junto a tu emulador

Opción 2: Desde línea de comandos
```bash
$ANDROID_HOME/emulator/emulator -avd Pixel_6_API_32
```

## Paso 4: Clonar el Repositorio

```bash
git clone https://github.com/btc2508/music-player-app.git
cd music-player-app
```

## Paso 5: Instalar Dependencias

```bash
npm install
```

## Paso 6: Ejecutar la Aplicación

### Opción 1: Comando directo (Recomendado)

Asegúrate de que el emulador está corriendo, luego:

```bash
npm run android
```

### Opción 2: Con servidor de desarrollo

Terminal 1:
```bash
npm start
```

Terminal 2:
```bash
npm run android
```

### Opción 3: Con dispositivo físico

1. Conecta tu Android por USB
2. Activa modo de desarrollador:
   - Ve a Configuración > Acerca del teléfono
   - Toca "Número de compilación" 7 veces
   - Regresa a Configuración > Opciones de desarrollador
   - Activa "Depuración por USB"

3. Ejecuta:
```bash
npm run android
```

## 🎨 Configurar el Icono de la App

### Paso 1: Crear tu Icono

- Diseña un icono de **1024x1024 px** (PNG o JPG), o
- Descarga uno de estos sitios:
  - [Flaticon](https://www.flaticon.com)
  - [Icons8](https://icons8.com)
  - [Material Design Icons](https://fonts.google.com/icons)

### Paso 2: Generar Iconos para Diferentes Resoluciones

Ve a: **https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html**

1. Haz clic en "Upload"
2. Selecciona tu imagen
3. Ajusta el tamaño y la forma si es necesario
4. Haz clic en "Download .zip"

### Paso 3: Copiar a tu Proyecto

1. Extrae el archivo ZIP descargado
2. Copia la carpeta `res` completa
3. Reemplaza la carpeta `res` en:
   ```
   music-player-app/android/app/src/main/res/
   ```

Los archivos se verán así:
```
android/app/src/main/res/
├── mipmap-mdpi/
│   └── ic_launcher.png
├── mipmap-hdpi/
│   └── ic_launcher.png
├── mipmap-xhdpi/
│   └── ic_launcher.png
├── mipmap-xxhdpi/
│   └── ic_launcher.png
├── mipmap-xxxhdpi/
│   └── ic_launcher.png
└── ... otras carpetas
```

### Paso 4: Compilar con el Nuevo Icono

```bash
npm run android
```

**¡Listo! Tu app mostrará el nuevo icono.**

## 📝 Cambiar el Nombre de la App

### Opción 1: Editar AndroidManifest.xml

Abre: `android/app/src/main/AndroidManifest.xml`

Busca esta línea:
```xml
<application
  android:label="Mi Música"
  ...
>
```

Cambia `"Mi Música"` por el nombre deseado:
```xml
<application
  android:label="Mi App de Música"
  ...
>
```

### Opción 2: Editar app.json

Abre `app.json` y cambia:
```json
{
  "displayName": "Mi Música"
}
```

Luego compila:
```bash
npm run android
```

## 🔄 Hot Reload

Durante el desarrollo, puedes hacer cambios sin recompilar:

1. Con el app corriendo, presiona `r` en la terminal para recargar
2. O presiona `d` en la terminal para abrir el menú de desarrollador

## 🧹 Limpiar y Reconstruir

Si tienes problemas, intenta esto:

```bash
# Limpia dependencias
rm -rf node_modules
rm package-lock.json

# Reinstala
npm install

# Limpia build de Android
cd android
./gradlew clean
cd ..

# Reconstruye
npm run android
```

## 🐛 Solucionar Problemas Comunes

### "Android SDK not found"

```bash
# Verifica que ANDROID_HOME está bien configurado
echo $ANDROID_HOME

# Si está vacío, revisa tu ~/.bash_profile o ~/.zshrc
```

### "Emulator not running"

```bash
# Abre Android Studio y lanza el emulador manualmente
# O ejecuta:
$ANDROID_HOME/emulator/emulator -avd Pixel_6_API_32
```

### "Port 8081 already in use"

```bash
# Windows:
netstat -ano | findstr :8081
taskkill /PID <PID> /F

# macOS/Linux:
lsof -i :8081
kill -9 <PID>
```

### "Module not found"

```bash
rm -rf node_modules
npm install
npm run android
```

### "Gradle build failed"

```bash
cd android
./gradlew clean
./gradlew build
cd ..
npm run android
```

## 💡 Consejos Útiles

1. **Desarrollo rápido**: Usa el emulador, es más rápido que compilar repetidamente
2. **Hot reload**: Presiona `r` en la terminal después de cambios
3. **Debugging**: Presiona `d` en la terminal para abrir herramientas de desarrollador
4. **Inspecciona elementos**: Usa React Native Debugger para inspector visual

## 📦 Editor Recomendado

- [Visual Studio Code](https://code.visualstudio.com/)
- Extensión: "ES7+ React/Redux/React-Native snippets"
- Extensión: "Prettier - Code formatter"

## ¿Necesitas Ayuda?

- 📖 [React Native Docs](https://reactnative.dev)
- 📱 [Android Developer Docs](https://developer.android.com)
- 💬 Abre un issue en GitHub

---

¡Listo para desarrollar en Android! 🚀
