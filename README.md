# 🐔 Control Galpón - Sistema de Alerta Temprana por Altas Temperaturas

**Asignatura:** DSY1105 - Desarrollo de Aplicaciones Móviles  
**Institución:** Duoc UC — Escuela de Informática y Telecomunicaciones  
**Evaluación:** Encargo Evaluación Parcial 4 (EP4) & Examen Final Transversal (EFT)  
**Estudiante:** sea.aravena@duocuc.cl (GitHub: `sea200615`)  
**Repositorio GitHub:** [https://github.com/sea200615/parcial2_aplicacion](https://github.com/sea200615/parcial2_aplicacion)  
**Contexto de Aplicación:** Empresa Avícola y Ganadera — Sede Melipilla  
**Documentación Técnica Completa:** 📄 [Ver DOCUMENTACION_TECNICA.md](DOCUMENTACION_TECNICA.md)

---

## 📋 Descripción del Proyecto
**Control Galpón** es una aplicación móvil nativa desarrollada para Android que soluciona la problemática de monitoreo ambiental en galpones avícolas y ganaderos (*pollos broiler, pavos de engorda y gallinas ponedoras*). Permite a operarios, supervisores y jefaturas supervisar en tiempo real las condiciones térmicas y de humedad, previniendo el estrés térmico y la mortandad de aves ante alzas de temperatura en terreno.

---

## 🚀 Requerimientos Integrados (EP4)

1. **Consumo de APIs Externas:**
   * Integración de **Open-Meteo REST API** vía Retrofit 2 + Gson para consultar clima real en tiempo real de Melipilla (`lat: -33.68, lon: -71.21`).
2. **Conexión a Microservicio Spring Boot:**
   * Cliente Retrofit REST configurado (`http://10.0.2.2:8080/api/v1/`) listo para interactuar con backend de Spring Boot (`GET /api/v1/galpones`, `POST /api/v1/acciones`, `POST /api/v1/alertas/{id}/confirmar`).
3. **Pruebas Unitarias (Unit Testing):**
   * Cobertura de pruebas locales con **JUnit 4** para la lógica de negocio de perfiles, cálculo de promedios térmicos y confirmación de alertas (`./gradlew test`).
4. **Generación de APK Firmado (Release):**
   * Configuración de firma digital en `app/build.gradle.kts` en el bloque `signingConfigs` listo para exportación en modo producción.
5. **Acceso Rápido por Roles:**
   * **Operario de Terreno:** Monitoreo de galpones y registro de acciones correctivas con captura de evidencia fotográfica.
   * **Supervisor de Granja:** Gestión de múltiples galpones y confirmación de alertas térmicas.
   * **Jefatura / Administración:** Dashboard ejecutivo con métricas y total de aves protegidas.
6. **Recursos Nativos Integrados:**
   * 🔔 **Notificaciones Nativas Android:** Envío de alertas de emergencia mediante `NotificationManager`.
   * 📷 **Cámara Nativa:** Captura de fotografías en terreno mediante `TakePicturePreview`.

---

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** Kotlin 2.2+
* **Interfaz de Usuario:** Jetpack Compose & Material 3
* **Arquitectura:** MVVM (Model - View - ViewModel) + Clean Architecture
* **Consumo de APIs:** Retrofit 2 + Gson + OkHttp3
* **Pruebas:** JUnit 4
* **Almacenamiento:** SharedPreferences (JSON local fallback)

---

## 📥 Pasos para Clonar y Ejecutar el Proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/sea200615/parcial2_aplicacion.git
   ```
2. **Abrir en Android Studio:**
   * Inicia Android Studio y selecciona **Open an Existing Project**, apuntando a la carpeta clonada `Alerta_Climatica`.
3. **Sincronizar Gradle:**
   * Espera a que Android Studio descargue las dependencias y sincronice el proyecto.
4. **Ejecutar en Emulador o Dispositivo:**
   * Conecta tu dispositivo físico o inicia un emulador Android (API 33 o superior recomendada) y presiona el botón **Run ▶**.
