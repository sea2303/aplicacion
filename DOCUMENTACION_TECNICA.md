# 📘 Documentación Técnica del Proyecto — Control Galpón

**Asignatura:** DSY1105 - Desarrollo de Aplicaciones Móviles  
**Institución:** Duoc UC — Escuela de Informática y Telecomunicaciones  
**Evaluación:** Encargo Evaluación Parcial 4 (EP4)  
**Proyecto:** **Control Galpón** — Sistema de Alerta Temprana y Monitoreo Climatológico Avícola  
**Sede / Contexto:** Empresa Avícola y Ganadera • Sede Melipilla  

---

## 📋 1. Descripción General del Sistema

**Control Galpón** es una solución móvil nativa en Android diseñada para prevenir el estrés térmico y la mortandad de aves en galpones avícolas (*pollos broiler, pavos de engorda, ponedoras y reproductoras*). La aplicación permite monitorear variables climáticas internas y externas en tiempo real, clasificar riesgos térmicos (Normal, Advertencia, Crítico), registrar acciones correctivas en terreno con evidencia fotográfica y notificar de inmediato a los supervisores.

---

## 🏗️ 2. Arquitectura de Software

La aplicación fue construida utilizando **Clean Architecture** y el patrón de diseño **MVVM (Model-View-ViewModel)** recomendado por Google Android, garantizando la separación de responsabilidades y la testeabilidad del código.

```
┌─────────────────────────────────────────────────────────────┐
│                    CAPA DE PRESENTACIÓN (UI)                │
│             Jetpack Compose + Material Design 3             │
└──────────────────────────────┬──────────────────────────────┘
                               │ (StateFlow / Events)
┌──────────────────────────────▼──────────────────────────────┐
│                    CAPA DE NEGOCIO (VIEWMODEL)              │
│      AuthViewModel • MonitoreoViewModel • RegistroAccion    │
└──────────────────────────────┬──────────────────────────────┘
                               │ (Repository Calls)
┌──────────────────────────────▼──────────────────────────────┐
│                    CAPA DE DATOS (REPOSITORY)               │
│                     MonitoreoRepository                     │
├──────────────────────────────┬──────────────────────────────┤
│    FUENTES LOCALES           │     FUENTES REMOTAS          │
│  - PreferencesHelper         │  - Open-Meteo Weather API    │
│    (SharedPreferences JSON)  │  - Microservicio Spring Boot │
└──────────────────────────────┴──────────────────────────────┘
```

---

## 🌐 3. Integración de APIs y Servicios Externos

### 3.1. Consumo de API Externa (Clima Real)
* **Proveedor:** Open-Meteo REST API (`https://api.open-meteo.com/`)
* **Ubicación Consultada:** Melipilla, Región Metropolitana (`lat: -33.68, lon: -71.21`)
* **Librerías Utilizadas:** Retrofit 2 + Gson Converter + OkHttp3
* **Archivos Relevantes:**
  * `data/network/weather/WeatherApiService.kt`
  * `data/network/weather/WeatherModels.kt`
* **Funcionalidad:** Muestra la temperatura, humedad y velocidad del viento del entorno exterior de la granja en tiempo real.

### 3.2. Conexión a Microservicio Propio (Spring Boot)
* **Base URL:** `http://10.0.2.2:8080/` (Host localhost mapeado desde el emulador de Android Studio)
* **Contrato de Endpoints REST:**
  * `GET /api/v1/galpones` — Obtiene el estado térmico de los galpones.
  * `GET /api/v1/alertas` — Lista las alertas térmicas emitidas.
  * `POST /api/v1/acciones` — Registra una acción correctiva realizada por el operario.
  * `POST /api/v1/alertas/{id}/confirmar` — Confirma la recepción de una alerta por parte del supervisor.
* **Archivos Relevantes:**
  * `data/network/api/BackendApiService.kt`
  * `data/network/api/BackendDtos.kt`
* **Mecanismo de Resiliencia (Fallback):** En caso de indisponibilidad o desconexión del backend Spring Boot durante demostraciones sin servidor, la app utiliza almacenamiento local seguro (`SharedPreferences`) para continuar operando sin interrupciones.

---

## 👥 4. Control de Acceso y Roles de Usuario

1. **Operario de Terreno:**
   * Consulta el estado de los galpones asignados.
   * Completa el formulario de registro de acciones preventivas/correctivas con observaciones y captura de fotos de evidencia.
2. **Supervisor de Granja:**
   * Visualiza alertas de temperatura en tiempo real.
   * Confirma la recepción de alertas térmicas.
   * Simula eventos de alerta crítica para pruebas de campo.
3. **Jefatura y Administración:**
   * Accede al **Dashboard Ejecutivo** con indicadores consolidados (total de aves protegidas, temperatura promedio, alertas pendientes).

---

## 🧪 5. Pruebas Unitarias (Unit Testing)

Se implementaron pruebas unitarias locales en el módulo `test` usando **JUnit 4** para asegurar el correcto funcionamiento de la lógica de negocio.

### Ubicación de los Tests:
`app/src/test/java/com/example/alerta_climatica/viewmodel/`

* `AuthViewModelTest.kt`: Valida la estructura de perfiles y usuarios.
* `MonitoreoLogicTest.kt`: Valida la clasificación de estados (Normal, Advertencia, Crítico), el cálculo de promedios térmicos y la confirmación de alertas.
* `RegistroAccionLogicTest.kt`: Valida el registro de medidas correctivas y el efecto de normalización térmica.

### Comando para ejecutar las pruebas desde consola:
```bash
./gradlew test
```

---

## 🔑 6. Generación de APK Firmado (Modo Release)

La aplicación cuenta con la configuración de compilación de producción en `app/build.gradle.kts` mediante el bloque `signingConfigs`:

```kotlin
signingConfigs {
    create("release") {
        storeFile = file("keystore/release-key.jks")
        storePassword = "password123"
        keyAlias = "aviclima_key"
        keyPassword = "password123"
    }
}
```

### Pasos para generar el APK Firmado desde Android Studio:
1. Ir al menú superior **Build > Generate Signed Bundle / APK...**
2. Seleccionar la opción **APK** y hacer clic en **Next**.
3. Seleccionar o crear la Keystore en la ruta `app/keystore/release-key.jks`.
4. Ingresar Alias (`aviclima_key`) y Contraseña (`password123`).
5. Seleccionar la variante de compilación **release** y hacer clic en **Create**.
6. El archivo `.apk` firmado se generará en `app/release/app-release.apk`.

### Comando alternativo por línea de comandos:
```bash
./gradlew assembleRelease
```

---

## 📄 7. Conclusión y Alineación con EFT

El proyecto **Aviclima** satisface todos los requisitos exigidos en el encargo de la Evaluación Parcial 4 (EP4), integrando la arquitectura Android moderna en Kotlin, consumo de APIs REST remotas, soporte para backend Spring Boot, almacenamiento resiliente local, pruebas unitarias automatizadas y preparación completa para entrega en producción (APK firmado).
