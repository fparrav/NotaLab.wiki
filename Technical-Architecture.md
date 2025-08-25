# 🏗️ Arquitectura Técnica

## 📋 **Stack Tecnológico**

### **Lenguajes y Frameworks**
- **Lenguaje**: Swift 6
- **Framework UI**: SwiftUI
- **Plataforma**: iOS 16.0+
- **Herramientas de Build**: Xcode 16.4.0

### **Dependencias**
- **Sin dependencias externas**: Proyecto completamente nativo
- **Configuración nativa**: SwiftUI y Foundation únicamente
- **Gestión de estado**: @State, @StateObject, @ObservableObject

## 🏛️ **Patrones de Arquitectura**

### **Model-View (MV) Pattern**
```swift
┌─────────────┐    ┌──────────────┐
│    View     │────│    Model     │
│ (SwiftUI)   │    │ (Business    │
│             │    │  Logic)      │
└─────────────┘    └──────────────┘
```

**Separación clara entre:**
- **Vista**: Componentes SwiftUI para presentación
- **Modelo**: Lógica de negocio para cálculos

### **MVVM para Gestión Compleja**
```swift
┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│    View     │────│  ViewModel   │────│    Model     │
│ (SwiftUI)   │    │ (Manager)    │    │ (Data)       │
│             │    │              │    │              │
└─────────────┘    └──────────────┘    └──────────────┘
```

**Ejemplos**:
- `OnboardingManager` gestiona estado de tutorial
- `ProfileManager` maneja perfiles de configuración

## 📦 **Componentes Principales**

### **1. Punto de Entrada**
```swift
// NotaLabApp.swift
@main
struct NotaLabApp: App {
    @StateObject private var onboardingManager = OnboardingManager()
    
    var body: some Scene {
        WindowGroup {
            // Condicional de onboarding vs vista principal
        }
    }
}
```

### **2. Vista Principal**
```swift
// ContentView.swift
struct ContentView: View {
    @State private var puntajeMaximo: String = "100"
    @State private var porcentajeExigencia: String = "60"
    // ... más estados
}
```

### **3. Modelo de Negocio**
```swift
// NotaCalculadora.swift
struct NotaCalculadora {
    static func calcularNotaParaPuntaje(
        puntaje: Double,
        puntajeMaximo: Double,
        porcentajeExigencia: Double,
        notaMinima: Double,
        notaMaxima: Double
    ) -> Double
}
```

## 🔄 **Flujo de Datos**

### **Arquitectura de Estado**
```mermaid
graph TB
    A[User Input] --> B[ContentView @State]
    B --> C[NotaCalculadora.calcular]
    C --> D[Business Logic]
    D --> E[Resultado]
    E --> F[ScaleView Display]
    
    G[OnboardingManager] --> H[@Published State]
    H --> I[WelcomeView/TutorialView]
    
    J[ProfileManager] --> K[UserDefaults]
    K --> L[Persistent Storage]
```

### **Gestión de Estado por Componente**

| Componente | Tipo de Estado | Persistencia |
|------------|----------------|--------------|
| ContentView | `@State` | Sesión |
| OnboardingManager | `@Published` | UserDefaults |
| ProfileManager | `@Published` | UserDefaults |
| ScaleView | `@State` | Sesión |

## 🎨 **Sistema de Diseño**

### **ModernUIComponents.swift**
```swift
// Sistema de colores
extension Color {
    static let primaryBlue = Color(red: 0.42, green: 0.62, blue: 1.0)
    static let secondaryLavender = Color(red: 0.66, green: 0.66, blue: 1.0)
    static let surfacePrimary = Color(red: 0.996, green: 0.996, blue: 0.996)
}

// Componentes reutilizables
struct GlassCard<Content: View>: View
struct ModernButton: View
struct ModernTextField: View
```

### **Efectos Visuales**
- **Glass Effects**: `.ultraThinMaterial` y `.thinMaterial`
- **Paleta de Colores**: Pasteles y neutros modernos
- **Animaciones**: Transiciones suaves con SwiftUI

## 🔧 **Gestión de Performance**

### **Optimizaciones Implementadas**
```swift
// LazyVStack para listas grandes
LazyVStack(spacing: 8) {
    ForEach(escalaCompleta.indices, id: \.self) { index in
        // Row content
    }
}

// Validación en tiempo real optimizada
private var esFormularioValido: Bool {
    // Validación eficiente
}
```

### **Estrategias de Rendimiento**
- **LazyVStack**: Para cargas eficientes de listas grandes
- **Validación en tiempo real**: Sin bloqueo de UI
- **Cálculos optimizados**: Incrementos configurables
- **State management**: Mínimo re-rendering

## 🏗️ **Arquitectura de Archivos**

### **Estructura Modular**
```
📁 Core/
├── NotaLabApp.swift              # Entry point
├── ContentView.swift             # Main UI
├── ScaleView.swift              # Scale display
└── NotaCalculadora.swift        # Business logic

📁 Onboarding/
├── OnboardingManager.swift      # State management
├── WelcomeView.swift           # Welcome screen
├── TutorialView.swift          # Interactive tutorial
└── AboutView.swift             # Credits & info

📁 Profile Management/
├── ProfileManager.swift        # Profile logic
├── ProfileManagementViews.swift # Profile UI
└── ConfigurationProfile.swift  # Data model

📁 UI Components/
├── ModernUIComponents.swift    # Reusable components
└── Assets.xcassets/            # Visual resources

📁 Legacy Support/
├── AppDelegate.swift           # iOS lifecycle
└── SceneDelegate.swift         # Scene management
```

## 🔄 **Ciclo de Vida de la Aplicación**

### **Scene-Based Architecture**
```swift
1. App Launch → NotaLabApp
2. Check Onboarding → OnboardingManager
3. Conditional Flow:
   ├── First Time → WelcomeView → TutorialView
   └── Returning → ContentView
4. Main Flow → ContentView ⇄ ScaleView
```

### **Estado de Onboarding**
```swift
// UserDefaults Keys
- hasSeenWelcome: Bool
- hasCompletedTutorial: Bool  
- currentTutorialStep: Int
- onboardingVersion: Int
```

## 🧪 **Testing Architecture**

### **Estructura de Tests**
```
📁 NotaLabTests/
├── UnitTests/                   # Lógica de negocio
├── IntegrationTests/           # Interacción componentes
├── TestUtilities/              # Helpers de testing
└── TestPlans/                  # Planes de ejecución

📁 NotaLabUITests/
└── UITests/                    # Tests de interfaz
```

### **Targets de Testing**
- **NotaLabTests**: iOS Unit Testing Bundle
- **NotaLabUITests**: iOS UI Testing Bundle

## 🔐 **Configuración de Seguridad**

### **Permisos y Privacidad**
- **Sin permisos especiales**: No requiere acceso a datos sensibles
- **LocalStorage**: Solo UserDefaults para preferencias
- **Sin red**: Aplicación completamente offline

### **Bundle Configuration**
```xml
<!-- Info.plist -->
<key>CFBundleDisplayName</key>
<string>NotaLab</string>
<key>CFBundleIdentifier</key>
<string>com.felipe.notalab.app2024</string>
<key>LSRequiresIPhoneOS</key>
<true/>
```

## 📊 **Diagramas de Arquitectura**

### **Diagrama de Componentes**
```mermaid
graph TB
    subgraph "Presentation Layer"
        CV[ContentView]
        SV[ScaleView]
        WV[WelcomeView]
        TV[TutorialView]
        AV[AboutView]
    end
    
    subgraph "Business Logic"
        NC[NotaCalculadora]
        OM[OnboardingManager]
        PM[ProfileManager]
    end
    
    subgraph "Data Layer"
        UD[UserDefaults]
        CP[ConfigurationProfile]
    end
    
    CV --> NC
    CV --> SV
    CV --> PM
    OM --> WV
    OM --> TV
    PM --> UD
    PM --> CP
```

### **Flujo de Navegación**
```mermaid
stateDiagram-v2
    [*] --> Launch
    Launch --> OnboardingCheck
    OnboardingCheck --> Welcome: First Time
    OnboardingCheck --> MainApp: Returning User
    Welcome --> Tutorial: Start Tutorial
    Welcome --> MainApp: Skip
    Tutorial --> MainApp: Complete
    MainApp --> ScaleView: Generate Scale
    MainApp --> About: View Credits
    ScaleView --> MainApp: Close
    About --> MainApp: Close
```

## 🔧 **Consideraciones de Desarrollo**

### **Swift 6 Features Utilizadas**
- **Strict Concurrency**: Actor isolation para thread safety
- **Type Safety**: Uso extensivo del sistema de tipos
- **Modern Syntax**: Async/await donde aplicable

### **SwiftUI Best Practices**
- **Single Source of Truth**: Estado centralizado
- **Composition**: Componentes pequeños y reutilizables
- **Declarative UI**: Descripción del estado deseado

### **Performance Considerations**
- **Minimal State**: Solo el estado necesario
- **Efficient Updates**: Re-rendering optimizado
- **Memory Management**: ARC y weak references donde necesario