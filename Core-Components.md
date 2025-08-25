# 🧩 Componentes Principales

## 📋 **Descripción General**

NotaLab está construido sobre una arquitectura modular con componentes especializados que trabajan en conjunto para proporcionar la funcionalidad de cálculo de escalas de notas del sistema educativo chileno.

## 🏛️ **Componentes Core**

### **1. NotaLabApp.swift**
**Función**: Punto de entrada de la aplicación
**Tipo**: Scene-based App with SwiftUI

```swift
@main
struct NotaLabApp: App {
    @StateObject private var onboardingManager = OnboardingManager()
    
    var body: some Scene {
        WindowGroup {
            Group {
                if onboardingManager.shouldShowWelcome {
                    WelcomeView(onboardingManager: onboardingManager)
                } else {
                    ContentView()
                        .environmentObject(onboardingManager)
                }
            }
        }
    }
}
```

**Responsabilidades**:
- ✅ Inicialización de la aplicación
- ✅ Gestión del flujo de onboarding
- ✅ Inyección de dependencias (OnboardingManager)
- ✅ Configuración de la jerarquía de vistas

---

### **2. ContentView.swift**
**Función**: Interfaz principal de usuario
**Tipo**: Vista SwiftUI con gestión de estado

**Estado Principal**:
```swift
@State private var puntajeMaximo: String = "100"
@State private var porcentajeExigencia: String = "60"
@State private var notaMinima: String = "1.0"
@State private var notaMaxima: String = "7.0"
@State private var incremento: String = "1"
@State private var mostrarEscalaCompleta = false
```

**Responsabilidades**:
- ✅ Recolección de parámetros de entrada del usuario
- ✅ Validación de formulario en tiempo real
- ✅ Coordinación con NotaCalculadora para cálculos
- ✅ Navegación hacia ScaleView
- ✅ Integración con ProfileManager

**Características Clave**:
- **Formulario Interactivo**: Campos validados en tiempo real
- **Gestión de Perfiles**: Guardado y carga de configuraciones
- **UI Moderna**: Glass effects y diseño responsive
- **Navegación Fluida**: Transiciones hacia vista de escala

---

### **3. ScaleView.swift**
**Función**: Visualización de escalas de notas completas
**Tipo**: Vista de presentación con tabla de resultados

**Funcionalidades**:
```swift
// Generación de escala completa
private func generarEscalaCompleta() -> [EscalaItem] {
    var escala: [EscalaItem] = []
    let calculadora = NotaCalculadora()
    
    for puntaje in stride(from: 0, through: puntajeMaximo, by: incremento) {
        let nota = calculadora.calcularNotaParaPuntaje(
            puntaje: Double(puntaje),
            // ... parámetros
        )
        escala.append(EscalaItem(puntaje: puntaje, nota: nota))
    }
    return escala
}
```

**Responsabilidades**:
- ✅ Generación de escala completa de notas
- ✅ Presentación tabular de resultados
- ✅ Indicadores visuales de aprobación/reprobación
- ✅ Opciones de ordenamiento (ascendente/descendente)
- ✅ Export/sharing de resultados

**Características de UI**:
- **LazyVStack**: Rendimiento optimizado para listas grandes
- **Color Coding**: Verde para aprobado, rojo para reprobado
- **Responsive Design**: Adaptable a diferentes tamaños de pantalla

---

### **4. NotaCalculadora.swift**
**Función**: Modelo de negocio con algoritmo de cálculo
**Tipo**: Struct con métodos estáticos

**Algoritmo Principal**:
```swift
static func calcularNotaParaPuntaje(
    puntaje: Double,
    puntajeMaximo: Double,
    porcentajeExigencia: Double,
    notaMinima: Double,
    notaMaxima: Double
) -> Double {
    
    // Implementación del algoritmo chileno con dos segmentos lineales
    let puntajeExigencia = (porcentajeExigencia / 100.0) * puntajeMaximo
    
    let nota: Double
    if puntaje >= puntajeExigencia {
        // Segmento superior (lineal desde exigencia hasta máximo)
        nota = notaAprobacion + ((puntaje - puntajeExigencia) / (puntajeMaximo - puntajeExigencia)) * (notaMaxima - notaAprobacion)
    } else {
        // Segmento inferior (lineal desde 0 hasta exigencia)
        nota = notaMinima + (puntaje / puntajeExigencia) * (notaAprobacion - notaMinima)
    }
    
    return redondearSegunMetodoChileno(nota)
}
```

**Métodos Clave**:
- `calcularNotaParaPuntaje()`: Cálculo principal
- `redondearSegunMetodoChileno()`: Redondeo específico (≥5 → arriba)
- `generarEscalaCompleta()`: Generación de tabla completa

**Responsabilidades**:
- ✅ Implementación exacta del algoritmo chileno
- ✅ Manejo de dos segmentos lineales
- ✅ Redondeo según normativa educativa chilena
- ✅ Validación de parámetros de entrada

---

## 🎬 **Componentes de Onboarding**

### **5. OnboardingManager.swift**
**Función**: Gestión de estado de onboarding
**Tipo**: ObservableObject con persistencia

```swift
class OnboardingManager: ObservableObject {
    @Published var shouldShowWelcome: Bool
    @Published var shouldShowTutorial: Bool
    @Published var currentTutorialStep: Int
    
    // UserDefaults persistence
    private let currentOnboardingVersion = 1
}
```

**Responsabilidades**:
- ✅ Control del flujo de primera experiencia
- ✅ Persistencia de estado en UserDefaults
- ✅ Gestión de versiones de onboarding
- ✅ Control de progreso del tutorial

---

### **6. WelcomeView.swift**
**Función**: Pantalla de bienvenida
**Tipo**: Vista de primera impresión con animaciones

**Características**:
- **Animaciones de Entrada**: Logo y texto con efectos
- **Llamadas a Acción**: "Comenzar Tutorial" / "Saltar"
- **Diseño Atractivo**: Glass effects y gradientes
- **Lista de Características**: Resumen de funcionalidades

---

### **7. TutorialView.swift**
**Función**: Tutorial interactivo paso a paso
**Tipo**: Vista multi-paso con demos

**Estructura de Pasos**:
```swift
static let steps: [TutorialStepContent] = [
    TutorialStepContent(
        title: "Sistema Educacional Chileno",
        description: "NotaLab utiliza el algoritmo oficial...",
        imageName: "graduationcap.fill"
    ),
    // ... más pasos
]
```

**Demos Interactivos**:
- **Configuración**: Ejemplo de parámetros
- **Resultados**: Muestra de escala generada
- **Perfiles**: Gestión de configuraciones

---

### **8. AboutView.swift**
**Función**: Información del desarrollador y créditos
**Tipo**: Vista de créditos y atribuciones

**Contenido**:
- **Desarrollador**: Felipe Parra (@fparrav)
- **Propósito**: Fines educativos y práctica
- **Agradecimientos**: escaladenotas.cl
- **Herramientas**: Asistencia con IA
- **Enlaces**: GitHub y recursos

---

## 🎨 **Componentes de UI**

### **9. ModernUIComponents.swift**
**Función**: Sistema de diseño reutilizable
**Tipo**: Biblioteca de componentes UI

**Componentes Incluidos**:

#### **Sistema de Colores**
```swift
extension Color {
    static let primaryBlue = Color(red: 0.42, green: 0.62, blue: 1.0)
    static let secondaryLavender = Color(red: 0.66, green: 0.66, blue: 1.0)
    static let tertiaryMint = Color(red: 0.56, green: 1.0, blue: 0.66)
    // ... más colores
}
```

#### **GlassCard**
```swift
struct GlassCard<Content: View>: View {
    // Tarjeta con efecto de vidrio usando .ultraThinMaterial
}
```

#### **ModernButton**
```swift
struct ModernButton: View {
    enum ButtonStyle { case primary, secondary, tertiary, destructive }
    enum ButtonSize { case small, regular, large }
}
```

#### **ModernTextField**
```swift
struct ModernTextField: View {
    enum ValidationState { case none, valid, invalid }
    // TextField con validación visual
}
```

---

## 👤 **Componentes de Gestión de Perfiles**

### **10. ProfileManager.swift**
**Función**: Gestión de perfiles de configuración
**Tipo**: ObservableObject con persistencia

```swift
class ProfileManager: ObservableObject {
    @Published var profiles: [ConfigurationProfile] = []
    @Published var activeProfile: ConfigurationProfile?
    
    // CRUD operations
    func saveProfile(_ profile: ConfigurationProfile)
    func deleteProfile(_ profile: ConfigurationProfile)
    func loadProfile(_ profile: ConfigurationProfile)
}
```

---

### **11. ProfileManagementViews.swift**
**Función**: Interfaces para gestión de perfiles
**Tipo**: Colección de vistas especializadas

**Vistas Incluidas**:
- `ProfileSelectionView`: Lista de perfiles guardados
- `ProfileEditView`: Edición de configuraciones
- `ProfileCreationSheet`: Creación de nuevos perfiles

---

### **12. ConfigurationProfile.swift**
**Función**: Modelo de datos para perfiles
**Tipo**: Struct Codable

```swift
struct ConfigurationProfile: Codable, Identifiable {
    let id = UUID()
    var name: String
    var puntajeMaximo: Double
    var porcentajeExigencia: Double
    var notaMinima: Double
    var notaMaxima: Double
    var incremento: Int
    var dateCreated: Date
}
```

---

## 🔄 **Interacción entre Componentes**

### **Flujo de Datos Principal**
```mermaid
graph TB
    A[ContentView] --> B[NotaCalculadora]
    A --> C[ScaleView]
    B --> C
    A --> D[ProfileManager]
    D --> E[ConfigurationProfile]
    F[OnboardingManager] --> G[WelcomeView]
    F --> H[TutorialView]
    I[ModernUIComponents] --> A
    I --> C
    I --> G
    I --> H
```

### **Gestión de Estado**
```mermaid
stateDiagram-v2
    [*] --> App_Launch
    App_Launch --> Onboarding_Check
    Onboarding_Check --> Welcome_Flow: First Time
    Onboarding_Check --> Main_App: Returning
    Welcome_Flow --> Tutorial_Flow: Start Tutorial
    Welcome_Flow --> Main_App: Skip
    Tutorial_Flow --> Main_App: Complete
    Main_App --> Scale_View: Generate
    Main_App --> Profile_Management: Manage Profiles
    Scale_View --> Main_App: Done
    Profile_Management --> Main_App: Done
```

## 📊 **Métricas de Componentes**

| Componente | Líneas de Código* | Complejidad | Test Coverage |
|------------|------------------|-------------|---------------|
| NotaCalculadora | ~140 | Baja | Alta |
| ContentView | ~228 | Media | Media |
| ScaleView | ~237 | Media | Media |
| OnboardingManager | ~148 | Baja | Media |
| ModernUIComponents | ~419 | Media | Baja |
| ProfileManager | ~300+ | Media | Media |

*Aproximado basado en archivos actuales

## 🔧 **Configuración de Dependencias**

### **Inyección de Dependencias**
```swift
// En NotaLabApp.swift
@StateObject private var onboardingManager = OnboardingManager()

// En ContentView
@EnvironmentObject var onboardingManager: OnboardingManager
```

### **Shared State**
- **OnboardingManager**: Compartido via EnvironmentObject
- **ProfileManager**: Instancia local en ContentView
- **NotaCalculadora**: Métodos estáticos (sin estado)

---

## ✅ **Best Practices Implementadas**

- ✅ **Single Responsibility**: Cada componente tiene una función específica
- ✅ **Separation of Concerns**: Vista separada de lógica de negocio
- ✅ **Reusability**: Componentes UI reutilizables
- ✅ **State Management**: Estado mínimo y centralizado
- ✅ **Performance**: LazyVStack y actualizaciones eficientes
- ✅ **User Experience**: Animaciones y feedback visual