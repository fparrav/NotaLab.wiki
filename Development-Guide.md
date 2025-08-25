# 🔧 Guía de Desarrollo

## 👨‍💻 **Para Desarrolladores**

Esta guía está dirigida a desarrolladores que deseen contribuir, modificar o extender NotaLab. Cubre desde la configuración del entorno hasta las mejores prácticas de desarrollo.

## 📋 **Configuración del Entorno de Desarrollo**

### **Requisitos del Sistema**
- **macOS**: 13.0+ (Ventura) recomendado
- **Xcode**: 16.4.0 o superior
- **Swift**: 6.0
- **iOS Target**: 16.0+
- **Git**: Para control de versiones

### **Herramientas Recomendadas**
- **Xcode**: IDE principal
- **Git**: Control de versiones
- **Terminal**: Para comandos de build
- **SF Symbols**: Para iconografía del sistema

### **Configuración Inicial**

#### **1. Clonar el Repositorio**
```bash
git clone <repository-url>
cd NotaLab
```

#### **2. Configurar Xcode Project**
⚠️ **Importante**: El `project.pbxproj` es un placeholder. Debes crear un nuevo proyecto:

```bash
# Crear backup de archivos
mkdir backup
cp *.swift backup/
cp -r Assets.xcassets backup/

# Crear nuevo proyecto Xcode
# Luego restaurar archivos desde backup
```

#### **3. Verificar Configuración**
```swift
// En Build Settings verificar:
- Swift Language Version: Swift 6
- iOS Deployment Target: 16.0
- Enable Experimental Features: DebugDescriptionMacro
```

## 🏗️ **Arquitectura de Desarrollo**

### **Estructura del Proyecto**
```
NotaLab/
├── 📁 Core/
│   ├── NotaLabApp.swift              # Entry point
│   ├── ContentView.swift             # Main UI
│   ├── ScaleView.swift              # Results display
│   └── NotaCalculadora.swift        # Business logic
│
├── 📁 Onboarding/
│   ├── OnboardingManager.swift      # State management
│   ├── WelcomeView.swift           # Welcome screen
│   ├── TutorialView.swift          # Tutorial flow
│   └── AboutView.swift             # Credits
│
├── 📁 Profile Management/
│   ├── ProfileManager.swift        # Profile logic
│   ├── ProfileManagementViews.swift # Profile UI
│   └── ConfigurationProfile.swift  # Data models
│
├── 📁 UI Components/
│   ├── ModernUIComponents.swift    # Design system
│   └── Assets.xcassets/            # Visual assets
│
└── 📁 Legacy/
    ├── AppDelegate.swift           # iOS lifecycle
    └── SceneDelegate.swift         # Scene management
```

### **Patrones de Desarrollo**

#### **Model-View (MV) para Core**
```swift
// Separación clara entre lógica y presentación
struct NotaCalculadora {          // Model
    static func calcular(...) -> Double
}

struct ContentView: View {        // View
    @State private var inputs
    // UI logic only
}
```

#### **MVVM para Features Complejas**
```swift
class OnboardingManager: ObservableObject {  // ViewModel
    @Published var state
    func businessLogic()
}

struct WelcomeView: View {                   // View
    @StateObject var manager: OnboardingManager
}
```

## 📝 **Estándares de Código**

### **Swift Coding Standards**

#### **Nomenclatura**
```swift
// ✅ Good
struct NotaCalculadora {
    static func calcularNotaParaPuntaje() -> Double
    private let puntajeMaximo: Double
}

// ❌ Avoid
struct noteCalc {
    static func calc() -> Double
    private let max: Double
}
```

#### **Documentación**
```swift
/**
 * Calcula la nota correspondiente a un puntaje según el sistema chileno
 * 
 * - Parameters:
 *   - puntaje: Puntaje obtenido (0 a puntajeMaximo)
 *   - puntajeMaximo: Puntaje total de la evaluación
 *   - porcentajeExigencia: Porcentaje necesario para aprobar (1-100)
 * - Returns: Nota calculada según algoritmo chileno
 */
static func calcularNotaParaPuntaje(
    puntaje: Double,
    puntajeMaximo: Double,
    porcentajeExigencia: Double
) -> Double {
    // Implementation
}
```

#### **Estructura de Archivos**
```swift
// Template para nuevos archivos
//
//  ComponentName.swift
//  NotaLab
//
//  Created by [Author] on [Date].
//  [Purpose description]
//

import SwiftUI

// MARK: - Main Component
struct ComponentName: View {
    // MARK: - Properties
    @State private var localState
    
    // MARK: - Body
    var body: some View {
        // Implementation
    }
    
    // MARK: - View Components
    private var subView: some View {
        // Sub-views
    }
    
    // MARK: - Methods
    private func helperMethod() {
        // Logic
    }
}

// MARK: - Supporting Types
struct SupportingStruct {
    // Related types
}

// MARK: - Preview
struct ComponentName_Previews: PreviewProvider {
    static var previews: some View {
        ComponentName()
    }
}
```

### **SwiftUI Best Practices**

#### **State Management**
```swift
// ✅ Single source of truth
@State private var userInput: String = ""

// ✅ Computed properties for derived state
private var isValid: Bool {
    !userInput.isEmpty && userInput.isNumeric
}

// ❌ Avoid multiple states for same data
@State private var userInput: String = ""
@State private var isUserInputValid: Bool = false  // Derived from userInput
```

#### **View Composition**
```swift
// ✅ Small, focused views
struct FormSection: View {
    var body: some View {
        VStack {
            InputField()
            ValidationMessage()
        }
    }
}

// ✅ Extract complex views
private var complexSection: some View {
    VStack {
        // Complex layout
    }
}
```

#### **Performance Optimization**
```swift
// ✅ Use LazyVStack for large lists
LazyVStack {
    ForEach(largeDataSet, id: \.id) { item in
        ItemRow(item: item)
    }
}

// ✅ Avoid unnecessary re-computations
private var expensiveComputation: SomeType {
    // Computed only when dependencies change
}
```

## 🧪 **Testing Strategy**

### **Test Architecture**
```
📁 Tests/
├── UnitTests/
│   ├── NotaCalculadoraTests.swift      # Business logic
│   ├── ValidationTests.swift          # Input validation
│   └── ProfileManagerTests.swift      # Profile management
│
├── IntegrationTests/
│   ├── ContentViewTests.swift         # UI integration
│   └── OnboardingFlowTests.swift      # User flows
│
├── UITests/
│   ├── EndToEndTests.swift           # Complete workflows
│   └── AccessibilityTests.swift      # Accessibility compliance
│
└── TestUtilities/
    └── TestHelpers.swift              # Shared test utilities
```

### **Unit Testing Guidelines**

#### **Testing NotaCalculadora**
```swift
class NotaCalculadoraTests: XCTestCase {
    
    func testCalculoEstandardChileno() {
        // Given
        let puntaje = 60.0
        let puntajeMaximo = 100.0
        let exigencia = 60.0
        
        // When
        let nota = NotaCalculadora.calcularNotaParaPuntaje(
            puntaje: puntaje,
            puntajeMaximo: puntajeMaximo,
            porcentajeExigencia: exigencia,
            notaMinima: 1.0,
            notaMaxima: 7.0
        )
        
        // Then
        XCTAssertEqual(nota, 4.0, accuracy: 0.01)
    }
    
    func testRedondeoChileno() {
        // Test specific rounding cases
        XCTAssertEqual(NotaCalculadora.redondear(5.24), 5.2)
        XCTAssertEqual(NotaCalculadora.redondear(5.25), 5.3)
        XCTAssertEqual(NotaCalculadora.redondear(5.26), 5.3)
    }
}
```

#### **Testing UI Components**
```swift
class ContentViewTests: XCTestCase {
    
    func testFormValidation() {
        // Given
        let view = ContentView()
        
        // When - simulate user input
        // Then - verify validation state
    }
    
    func testProfileIntegration() {
        // Test profile loading and saving
    }
}
```

### **Running Tests**

#### **From Xcode**
```
Product → Test (Cmd + U)
```

#### **From Terminal**
```bash
# Run all tests
xcodebuild test -project NotaLab.xcodeproj -scheme NotaLab -destination 'platform=iOS Simulator,name=iPhone 16'

# Run specific test suite
xcodebuild test -project NotaLab.xcodeproj -scheme NotaLab -only-testing:NotaLabTests/NotaCalculadoraTests

# Run UI tests
xcodebuild test -project NotaLab.xcodeproj -scheme NotaLab -only-testing:NotaLabUITests
```

## 🔄 **Git Workflow**

### **Branch Strategy**
```
main
├── develop
├── feature/onboarding-improvements
├── feature/profile-management
├── bugfix/calculation-precision
└── hotfix/critical-bug
```

### **Commit Messages**
```bash
# Format: type(scope): description

feat(calculator): implement Chilean rounding method
fix(ui): resolve validation state inconsistency
docs(readme): update installation instructions
test(calculator): add edge case coverage
refactor(components): extract reusable UI elements
```

### **Pull Request Process**
1. **Create Feature Branch**
```bash
git checkout -b feature/new-functionality
```

2. **Develop and Test**
```bash
git add .
git commit -m "feat(scope): description"
```

3. **Push and Create PR**
```bash
git push origin feature/new-functionality
# Create PR in GitHub
```

4. **Review Requirements**
- ✅ All tests passing
- ✅ Code review approved
- ✅ Documentation updated
- ✅ No merge conflicts

## 🚀 **Build and Deployment**

### **Build Configurations**

#### **Debug Configuration**
```swift
// Build Settings
- Swift Optimization Level: -Onone (for previews)
- Generate Debug Information: Yes
- Enable Testability: Yes
```

#### **Release Configuration**
```swift
// Build Settings  
- Swift Optimization Level: -O
- Generate Debug Information: No
- Enable Testability: No
- Dead Code Stripping: Yes
```

### **Deployment Commands**

#### **Build for Testing**
```bash
xcodebuild clean build-for-testing \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -destination 'platform=iOS Simulator,name=iPhone 16'
```

#### **Archive for Distribution**
```bash
xcodebuild archive \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -archivePath NotaLab.xcarchive
```

## 🎨 **UI Development Guidelines**

### **Design System Usage**

#### **Colors**
```swift
// Use predefined colors from ModernUIComponents
Color.primaryBlue        // Main accent
Color.secondaryLavender  // Secondary accent
Color.surfacePrimary     // Background
Color.textPrimary        // Main text
Color.textSecondary      // Secondary text
```

#### **Components**
```swift
// Use standardized components
GlassCard {
    // Content with glass effect
}

ModernButton(
    title: "Action",
    action: { },
    style: .primary,
    size: .regular
)

ModernTextField(
    title: "Label",
    text: $binding,
    validation: .valid
)
```

#### **Animations**
```swift
// Standard animation patterns
withAnimation(.easeInOut(duration: 0.3)) {
    // State changes
}

// Spring animations for interactive elements
withAnimation(.spring(response: 0.6, dampingFraction: 0.8)) {
    // Interactive feedback
}
```

### **Accessibility Guidelines**

#### **VoiceOver Support**
```swift
Button("Generate Scale") { }
    .accessibilityLabel("Generate grade scale")
    .accessibilityHint("Creates a complete grade conversion table")
```

#### **Dynamic Type**
```swift
Text("Title")
    .font(.title2)  // Automatically scales with user preferences
```

#### **Color Contrast**
- Ensure 4.5:1 contrast ratio minimum
- Test with color blindness simulators
- Provide alternative indicators (not just color)

## 🔧 **Advanced Development**

### **Custom PropertyWrappers**
```swift
@propertyWrapper
struct ValidatedInput {
    private var value: String = ""
    private let validator: (String) -> Bool
    
    var wrappedValue: String {
        get { value }
        set { value = validator(newValue) ? newValue : value }
    }
    
    var projectedValue: Bool {
        validator(value)
    }
    
    init(validator: @escaping (String) -> Bool) {
        self.validator = validator
    }
}

// Usage
struct FormView: View {
    @ValidatedInput(validator: { $0.isNumeric }) 
    private var puntajeMaximo: String
    
    var body: some View {
        TextField("Puntaje Máximo", text: $puntajeMaximo)
            .foregroundColor($puntajeMaximo ? .primary : .red)
    }
}
```

### **Performance Profiling**

#### **Using Instruments**
```bash
# Profile memory usage
Product → Profile → Allocations

# Profile UI performance  
Product → Profile → SwiftUI
```

#### **Performance Metrics**
- **Memory Usage**: < 50MB typical
- **Launch Time**: < 2 seconds cold start
- **UI Responsiveness**: 60fps target

### **Error Handling**
```swift
enum NotaLabError: LocalizedError {
    case invalidInput(String)
    case calculationError
    case profileNotFound
    
    var errorDescription: String? {
        switch self {
        case .invalidInput(let field):
            return "Invalid input in \(field)"
        case .calculationError:
            return "Unable to calculate grade"
        case .profileNotFound:
            return "Profile not found"
        }
    }
}

// Usage
do {
    let result = try calculate(input)
} catch let error as NotaLabError {
    // Handle specific errors
    showError(error.localizedDescription)
} catch {
    // Handle unexpected errors
    showError("An unexpected error occurred")
}
```

## 📚 **Resources and References**

### **Development Resources**
- **Apple Developer Documentation**: [developer.apple.com](https://developer.apple.com)
- **Swift.org**: Official Swift language guide
- **SwiftUI Tutorials**: Apple's official tutorials
- **Human Interface Guidelines**: iOS design principles

### **Project-Specific Resources**
- **Chilean Education System**: Ministry of Education regulations
- **escaladenotas.cl**: Reference implementation
- **Project Repository**: Source code and issues

### **Community**
- **Swift Forums**: Community discussions
- **iOS Dev Slack**: Real-time community chat
- **Stack Overflow**: Technical Q&A

## 🤝 **Contributing**

### **How to Contribute**
1. **Fork the repository**
2. **Create feature branch**
3. **Make changes with tests**
4. **Update documentation**
5. **Submit pull request**

### **Contribution Guidelines**
- ✅ Follow coding standards
- ✅ Include unit tests
- ✅ Update documentation
- ✅ Respect existing architecture
- ✅ Consider accessibility

### **Types of Contributions**
- 🐛 **Bug Fixes**: Resolve issues
- ✨ **Features**: New functionality
- 📚 **Documentation**: Improve guides
- 🧪 **Tests**: Increase coverage
- 🎨 **UI/UX**: Design improvements

### **Getting Help**
- **Documentation**: Start with this wiki
- **Issues**: Check existing GitHub issues
- **Discussions**: Use GitHub Discussions for questions
- **Contact**: Reach out to maintainers

---

**¡Feliz desarrollo! 🎉**

Para más información, consulta [Arquitectura Técnica](./Technical-Architecture) y [Componentes Principales](./Core-Components).