Welcome to the NotaLab wiki!
# 🧮 NotaLab - Calculadora de Escalas de Notas Chilenas

¡Bienvenido al wiki oficial de NotaLab! Esta aplicación iOS implementa el algoritmo oficial del sistema educativo chileno para calcular escalas de notas de manera precisa y profesional.

## 🎯 **Propósito del Proyecto**

NotaLab es una aplicación iOS desarrollada en Swift 6 que implementa el cálculo de escalas de notas según el sistema educativo chileno, tal como lo define el Ministerio de Educación. Diseñada como herramienta educativa y de práctica en Swift.

**Nota importante**: Este proyecto fue desarrollado con fines educativos y de práctica en Swift. Se utilizaron herramientas de IA durante el desarrollo para asistir con la implementación y el aprendizaje.

## ✨ **Características Principales**

- ✅ **Algoritmo Oficial**: Implementa el método chileno con dos segmentos lineales
- ✅ **Redondeo Preciso**: Aplicación correcta del redondeo decimal chileno (redondeo hacia arriba si el dígito de las centésimas es ≥ 5)
- ✅ **Interfaz Moderna**: Desarrollada completamente en SwiftUI con efectos de vidrio
- ✅ **Arquitectura Scene-Based**: Sin dependencias de Storyboard
- ✅ **Swift 6**: Utiliza las características más modernas del lenguaje
- ✅ **Sistema de Onboarding**: Experiencia de bienvenida para nuevos usuarios
- ✅ **Gestión de Perfiles**: Configuraciones guardadas reutilizables

## 📋 **Navegación del Wiki**

- [⚙️ **Instalación y Configuración**](./02-Setup-and-Installation) - Configurar el entorno de desarrollo
- [📖 **Guía de Usuario**](./03-Usage-Guide) - Cómo usar la aplicación
- [🇨🇱 **Sistema de Calificación Chileno**](./04-Chilean-Grading-System) - Contexto educativo
- [🏗️ **Arquitectura Técnica**](./05-Technical-Architecture) - Detalles de la implementación
- [🧩 **Componentes Principales**](./06-Core-Components) - Documentación de componentes
- [🔧 **Guía de Desarrollo**](./07-Development-Guide) - Para desarrolladores
- [🧪 **Documentación de Pruebas**](./08-Testing-Documentation) - Tests y validación

## 🏗️ **Arquitectura del Proyecto**

```
NotaLab/
├── NotaLabApp.swift          → Punto de entrada de la aplicación
├── ContentView.swift         → Vista principal con formulario
├── ScaleView.swift          → Vista de presentación de escalas
├── NotaCalculadora.swift    → Lógica de cálculo (modelo)
├── OnboardingManager.swift  → Gestión de onboarding
├── WelcomeView.swift        → Pantalla de bienvenida
├── TutorialView.swift       → Tutorial interactivo
├── AboutView.swift          → Información del desarrollador
├── ModernUIComponents.swift → Componentes UI reutilizables
├── ProfileManager.swift    → Gestión de perfiles
└── Assets.xcassets/         → Recursos gráficos
```

## 🙏 **Reconocimientos**

- **Inspiración**: [escaladenotas.cl](https://escaladenotas.cl) por la referencia del sistema chileno
- **Desarrollador**: Felipe Parra (@fparrav)
- **Propósito**: Educativo y práctica en Swift
- **Herramientas**: Asistencia con IA para aprendizaje y mejores prácticas

## 📱 **Compatibilidad**

- **Plataforma**: iOS 16.0+
- **Lenguaje**: Swift 6
- **Framework**: SwiftUI
- **Herramientas**: Xcode 16.4.0+
- **Simuladores**: iPhone/iPad

## 🚀 **Inicio Rápido**

1. **Clonar el repositorio**
2. **Crear proyecto Xcode** (ver [Instalación](./02-Setup-and-Installation))
3. **Copiar archivos Swift** al nuevo proyecto
4. **Configurar target** a iOS 16+
5. **Compilar y ejecutar**

## 📄 **Licencia**

Este proyecto tiene fines educativos. Ver términos específicos en el repositorio principal.