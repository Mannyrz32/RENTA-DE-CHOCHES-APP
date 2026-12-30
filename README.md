# CarRent v1 — Aplicación Android

Aplicación móvil nativa para Android desarrollada en **Kotlin** con **Jetpack Compose**, orientada a la gestión y renta de vehículos. El proyecto está estructurado con Gradle (Kotlin DSL), integración de servicios de **Firebase** y soporte para **Cardinal Mobile SDK** (`cardinalmobilesdk`).

---

## Características Técnicas

- **Android Moderno con Kotlin & Jetpack Compose:** Configurado con los plugins oficiales de Android Application, Kotlin Android y Kotlin Compose.
- **Integración con Firebase:** Incluye el plugin de Google Services (`com.google.gms:google-services:4.4.2`) en el archivo de compilación principal.
- **Soporte de Pagos (`Cardinal Mobile SDK`):** Repositorio Maven público de Cardinal Commerce configurado en `settings.gradle.kts` (`https://cardinalcommerce.jfrog.io/artifactory/android`) para la gestión de dependencias del SDK.
- **Configuración de Gradle Optimizada:** Uso de AndroidX, estilo de código oficial de Kotlin (`kotlin.code.style=official`) y clases `R` no transitivas (`android.nonTransitiveRClass=true`) para reducir el tamaño del APK.

---

## Estructura Base del Proyecto

```text
CarRent v1/
├── app/                   # Módulo principal de la aplicación Android
├── build.gradle.kts       # Configuración de plugins y dependencias de compilación
├── settings.gradle.kts    # Definición de repositorios (Google, MavenCentral, Cardinal)
├── gradle.properties      # Propiedades de la JVM, AndroidX y Kotlin
├── gradlew / gradlew.bat  # Scripts de Gradle Wrapper (Linux/macOS y Windows)
└── .gitignore             # Exclusión de archivos temporales de Android Studio y compilación
```

# CarRent v1 — Android Application

Native Android mobile application built with **Kotlin** and **Jetpack Compose**, focused on vehicle management and rental. The project is structured with Gradle (Kotlin DSL), **Firebase** services integration, and support for the **Cardinal Mobile SDK** (`cardinalmobilesdk`).

---

## Technical Features

- **Modern Android with Kotlin & Jetpack Compose:** Configured with the official Android Application, Kotlin Android, and Kotlin Compose plugins.
- **Firebase Integration:** Includes the Google Services plugin (`com.google.gms:google-services:4.4.2`) in the top-level build file.
- **Payment Support (`Cardinal Mobile SDK`):** Public Cardinal Commerce Maven repository configured in `settings.gradle.kts` (`https://cardinalcommerce.jfrog.io/artifactory/android`) for SDK dependency management.
- **Optimized Gradle Configuration:** Uses AndroidX, the official Kotlin code style (`kotlin.code.style=official`), and non-transitive `R` classes (`android.nonTransitiveRClass=true`) to reduce APK size.

---

## Base Project Structure

```text
CarRent v1/
├── app/                   # Main Android application module
├── build.gradle.kts       # Plugin and build dependency configuration
├── settings.gradle.kts    # Repository definitions (Google, MavenCentral, Cardinal)
├── gradle.properties      # JVM, AndroidX, and Kotlin properties
├── gradlew / gradlew.bat  # Gradle Wrapper scripts (Linux/macOS and Windows)
└── .gitignore             # Excludes Android Studio temporary and build files
