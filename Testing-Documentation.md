# 🧪 Documentación de Pruebas

## 📋 **Descripción General**

NotaLab implementa una estrategia de testing integral que cubre desde pruebas unitarias de lógica de negocio hasta pruebas de interfaz de usuario completas. Esta documentación describe la arquitectura de testing, cómo ejecutar las pruebas y cómo contribuir con nuevas pruebas.

## 🏗️ **Arquitectura de Testing**

### **Estructura de Directorios**
```
📁 NotaLabTests/
├── UnitTests/
│   ├── NotaCalculadoraTests.swift      # Tests de lógica de cálculo
│   ├── ConfigurationProfileTests.swift # Tests de modelo de perfiles
│   ├── ValidationTests.swift          # Tests de validación
│   ├── ProfileManagerTests.swift      # Tests de gestión de perfiles
│   └── ModernUIComponentsTests.swift  # Tests de componentes UI
│
├── IntegrationTests/
│   ├── ContentViewTests.swift         # Tests de integración UI
│   ├── ScaleViewTests.swift          # Tests de vista de escala
│   └── ProfileManagementViewsTests.swift # Tests de gestión UI
│
├── TestUtilities/
│   └── TestUtilities.swift           # Helpers y utilidades
│
└── TestConfiguration.swift           # Configuración general

📁 NotaLabUITests/
└── UITests/
    ├── EndToEndTests.swift           # Tests extremo a extremo
    ├── AccessibilityTests.swift      # Tests de accesibilidad
    └── PerformanceTests.swift       # Tests de rendimiento
```

### **Targets de Testing**
- **NotaLabTests**: iOS Unit Testing Bundle
- **NotaLabUITests**: iOS UI Testing Bundle

## 🧩 **Tipos de Pruebas**

### **1. Unit Tests (Pruebas Unitarias)**

#### **NotaCalculadoraTests.swift**
**Propósito**: Validar la precisión del algoritmo de cálculo chileno

**Casos de Prueba Clave**:
```swift
func testCalculoEstandardChileno() {
    // Verifica cálculo con parámetros estándar
}

func testRedondeoSegunMetodoChileno() {
    // Valida redondeo específico chileno (≥5 → arriba)
}

func testSegmentoInferior() {
    // Prueba cálculos bajo el punto de exigencia
}

func testSegmentoSuperior() {
    // Prueba cálculos sobre el punto de exigencia
}

func testCasosExtremos() {
    // Valida puntaje 0 y puntaje máximo
}
```

**Ejemplo de Test**:
```swift
func testCalculoConExigencia60Porciento() {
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
```

#### **ValidationTests.swift**
**Propósito**: Verificar validación de entrada de usuario

**Casos de Prueba**:
- Validación de rangos numéricos
- Validación de coherencia entre parámetros
- Validación de formatos de entrada

#### **ProfileManagerTests.swift**
**Propósito**: Testing de gestión de perfiles

**Casos de Prueba**:
- Guardado y carga de perfiles
- Persistencia en UserDefaults
- Gestión de perfiles duplicados

### **2. Integration Tests (Pruebas de Integración)**

#### **ContentViewTests.swift**
**Propósito**: Validar integración entre UI y lógica de negocio

**Casos de Prueba**:
```swift
func testFormularioValidoHabilitaBoton() {
    // Verifica que formulario válido habilita generación
}

func testCargaDePerfilActualizaFormulario() {
    // Valida que cargar perfil actualiza todos los campos
}

func testGeneracionEscalaNavigaAVistaResultados() {
    // Confirma navegación correcta tras generar escala
}
```

#### **ScaleViewTests.swift**
**Propósito**: Testing de visualización de escalas

**Casos de Prueba**:
- Generación correcta de tabla completa
- Aplicación de códigos de color
- Funcionalidad de ordenamiento

### **3. UI Tests (Pruebas de Interfaz)**

#### **EndToEndTests.swift**
**Propósito**: Flujos completos de usuario

**Casos de Prueba**:
```swift
func testFlujoPrimerUso() {
    // Onboarding → Tutorial → Uso normal
}

func testFlujoGeneracionEscala() {
    // Configurar → Generar → Revisar resultados
}

func testFlujoGestionPerfiles() {
    // Crear → Guardar → Cargar → Usar perfil
}
```

#### **AccessibilityTests.swift**
**Propósito**: Verificar accesibilidad y VoiceOver

**Casos de Prueba**:
- Navegación con VoiceOver
- Etiquetas de accesibilidad
- Soporte para Dynamic Type

#### **PerformanceTests.swift**
**Propósito**: Validar rendimiento de la aplicación

**Casos de Prueba**:
- Tiempo de lanzamiento de la app
- Tiempo de generación de escalas grandes
- Uso de memoria durante operaciones

## 🎯 **Test Plans (Planes de Prueba)**

### **Estructura de Test Plans**
```
📁 TestPlans/
├── QuickTests.xctestplan       # Tests rápidos (< 30 seg)
├── UnitTests.xctestplan        # Solo tests unitarios
├── IntegrationTests.xctestplan # Tests de integración
└── FullTestSuite.xctestplan    # Suite completa
```

### **QuickTests.xctestplan**
**Propósito**: Tests rápidos para desarrollo iterativo
**Duración**: < 30 segundos
**Incluye**:
- Tests críticos de NotaCalculadora
- Validaciones básicas
- Smoke tests de UI

### **UnitTests.xctestplan**
**Propósito**: Tests unitarios completos
**Duración**: 1-2 minutos
**Incluye**:
- Todos los tests de lógica de negocio
- Tests de modelos de datos
- Tests de utilidades

### **IntegrationTests.xctestplan**
**Propósito**: Tests de integración entre componentes
**Duración**: 2-5 minutos
**Incluye**:
- Tests de integración UI-Logic
- Tests de flujo de datos
- Tests de persistencia

### **FullTestSuite.xctestplan**
**Propósito**: Suite completa para CI/CD
**Duración**: 5-10 minutos
**Incluye**:
- Todos los tests unitarios
- Todos los tests de integración
- Tests de UI críticos
- Tests de rendimiento

## 🚀 **Ejecutar Tests**

### **Desde Xcode**

#### **Tests Individuales**
```
1. Navegar a Test Navigator (Cmd + 6)
2. Encontrar test específico
3. Click en el ícono de play junto al test
```

#### **Test Suite Completa**
```
Product → Test (Cmd + U)
```

#### **Test Plan Específico**
```
1. Product → Test Plan → [Seleccionar Plan]
2. Product → Test (Cmd + U)
```

### **Desde Terminal**

#### **Tests Rápidos**
```bash
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -testPlan QuickTests \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'
```

#### **Tests Unitarios**
```bash
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -testPlan UnitTests \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'
```

#### **Suite Completa**
```bash
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -testPlan FullTestSuite \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'
```

#### **Tests Específicos**
```bash
# Solo NotaCalculadoraTests
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -only-testing:NotaLabTests/NotaCalculadoraTests \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'

# Solo UI Tests
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -only-testing:NotaLabUITests \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'
```

## 📊 **Cobertura de Tests**

### **Objetivos de Cobertura**
- **Lógica de Negocio**: 95%+ (NotaCalculadora)
- **Modelos de Datos**: 90%+ (ConfigurationProfile)
- **Gestión de Estado**: 85%+ (Managers)
- **UI Critical Paths**: 80%+ (Flujos principales)

### **Verificar Cobertura**
```bash
# Generar reporte de cobertura
xcodebuild test \
  -project NotaLab.xcodeproj \
  -scheme NotaLab \
  -enableCodeCoverage YES \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'

# Ver reporte en Xcode
# Report Navigator → Coverage Tab
```

### **Métricas Actuales**
| Componente | Cobertura | Estado |
|------------|-----------|--------|
| NotaCalculadora | 95%+ | ✅ Excelente |
| ProfileManager | 85%+ | ✅ Buena |
| OnboardingManager | 80%+ | ✅ Buena |
| UI Components | 70%+ | ⚠️ Mejorable |
| Integration Flows | 75%+ | ✅ Buena |

## 🔧 **Configuración de Testing**

### **Scheme Configuration**
El scheme NotaLab debe incluir:
- **Test Action**: Configured
- **Test Targets**: NotaLabTests, NotaLabUITests
- **Code Coverage**: Enabled
- **Debug Information**: Enabled

### **Build Settings para Tests**
```swift
// Debug configuration for tests
ENABLE_TESTABILITY = YES
GCC_OPTIMIZATION_LEVEL = 0
SWIFT_OPTIMIZATION_LEVEL = -Onone
```

### **Simulators Recomendados**
- **iPhone 16** (iOS 18.6): Primary testing device
- **iPad Air** (iOS 18.6): Tablet testing
- **iPhone SE** (iOS 16.0): Minimum version testing

## 🛠️ **Utilities y Helpers**

### **TestUtilities.swift**
**Propósito**: Funciones helper para tests

```swift
class TestUtilities {
    static func createTestProfile() -> ConfigurationProfile {
        ConfigurationProfile(
            name: "Test Profile",
            puntajeMaximo: 100,
            porcentajeExigencia: 60,
            notaMinima: 1.0,
            notaMaxima: 7.0,
            incremento: 1
        )
    }
    
    static func createMockCalculatorInput() -> CalculatorInput {
        // Crear datos de prueba estándar
    }
    
    static func clearUserDefaults() {
        // Limpiar datos de prueba
    }
}
```

### **Test Extensions**
```swift
extension Double {
    func isApproximately(_ other: Double, tolerance: Double = 0.01) -> Bool {
        abs(self - other) <= tolerance
    }
}

extension XCTestCase {
    func waitForElementToAppear(_ element: XCUIElement, timeout: TimeInterval = 5) {
        let predicate = NSPredicate(format: "exists == true")
        expectation(for: predicate, evaluatedWith: element, handler: nil)
        waitForExpectations(timeout: timeout, handler: nil)
    }
}
```

## 📈 **Métricas y Rendimiento**

### **Benchmarks de Rendimiento**
```swift
func testCalculationPerformance() {
    measure {
        // Generar escala completa 0-100 con incremento 1
        let _ = NotaCalculadora.generarEscalaCompleta(
            puntajeMaximo: 100,
            incremento: 1,
            // ... otros parámetros
        )
    }
    // Objetivo: < 0.01 segundos
}

func testUIResponsiveness() {
    measure(metrics: [XCTOSSignpostMetric.navigationTransition]) {
        // Navegar de ContentView a ScaleView
    }
    // Objetivo: < 0.5 segundos
}
```

### **Memory Leak Testing**
```swift
func testMemoryLeaks() {
    autoreleasepool {
        let manager = ProfileManager()
        // Operaciones que podrían causar leaks
        manager.saveProfile(testProfile)
        manager.loadProfile(testProfile)
        // Verificar que manager se libere correctamente
    }
}
```

## 🚨 **Debugging Tests**

### **Common Test Failures**

#### **"Element not found" en UI Tests**
```swift
// ❌ Problema
app.buttons["Generate Scale"].tap()

// ✅ Solución
let generateButton = app.buttons["Generate Scale"]
XCTAssertTrue(generateButton.waitForExistence(timeout: 5))
generateButton.tap()
```

#### **Floating Point Precision**
```swift
// ❌ Problema
XCTAssertEqual(nota, 4.0)

// ✅ Solución
XCTAssertEqual(nota, 4.0, accuracy: 0.01)
```

#### **Async Operations**
```swift
// ❌ Problema
profileManager.saveProfile(profile)
XCTAssertTrue(profileManager.profiles.contains(profile))

// ✅ Solución
let expectation = expectation(description: "Profile saved")
profileManager.saveProfile(profile) {
    expectation.fulfill()
}
waitForExpectations(timeout: 5)
XCTAssertTrue(profileManager.profiles.contains(profile))
```

### **Test Data Management**
```swift
override func setUp() {
    super.setUp()
    // Limpiar estado antes de cada test
    TestUtilities.clearUserDefaults()
}

override func tearDown() {
    // Limpiar después de cada test
    TestUtilities.clearUserDefaults()
    super.tearDown()
}
```

## 📝 **Escribir Nuevos Tests**

### **Template para Unit Test**
```swift
class NewComponentTests: XCTestCase {
    
    var component: NewComponent!
    
    override func setUp() {
        super.setUp()
        component = NewComponent()
    }
    
    override func tearDown() {
        component = nil
        super.tearDown()
    }
    
    func testBasicFunctionality() {
        // Given
        let input = "test input"
        
        // When
        let result = component.process(input)
        
        // Then
        XCTAssertEqual(result, "expected output")
    }
    
    func testEdgeCases() {
        // Test boundary conditions
    }
    
    func testErrorHandling() {
        // Test error scenarios
    }
}
```

### **Template para UI Test**
```swift
class NewFeatureUITests: XCTestCase {
    
    var app: XCUIApplication!
    
    override func setUp() {
        super.setUp()
        continueAfterFailure = false
        app = XCUIApplication()
        app.launch()
    }
    
    func testNewFeatureFlow() {
        // Navigate to feature
        app.buttons["Feature Button"].tap()
        
        // Interact with feature
        let textField = app.textFields["Input Field"]
        textField.tap()
        textField.typeText("test input")
        
        // Verify results
        app.buttons["Submit"].tap()
        XCTAssertTrue(app.staticTexts["Success Message"].exists)
    }
}
```

## 🎯 **Best Practices**

### **Test Naming**
```swift
// ✅ Good
func testCalculateGradeWithStandardChileanParameters()
func testRedondearSegunMetodoChilenoWith25ShouldRoundUp()
func testProfileManagerSaveProfileShouldPersistInUserDefaults()

// ❌ Avoid
func testCalc()
func testRound()
func testSave()
```

### **Test Organization**
- **Arrange-Act-Assert**: Estructura clara de tests
- **One Assertion per Test**: Enfoque específico
- **Descriptive Names**: Nombres que explican qué se está probando
- **Test Data Isolation**: Cada test independiente

### **Continuous Integration**
Tests deben ser:
- ✅ **Deterministic**: Siempre mismo resultado
- ✅ **Fast**: Ejecución rápida
- ✅ **Independent**: No dependen de otros tests
- ✅ **Repeatable**: Ejecutables múltiples veces

## 📚 **Referencias**

### **Apple Testing Resources**
- [XCTest Framework Reference](https://developer.apple.com/documentation/xctest)
- [UI Testing Fundamentals](https://developer.apple.com/videos/play/wwdc2019/403/)
- [Testing in Xcode](https://developer.apple.com/documentation/xcode/testing-your-apps-in-xcode)

### **Best Practices**
- [iOS Unit Testing Guidelines](https://www.raywenderlich.com/21020457-ios-unit-testing-and-ui-testing-tutorial)
- [SwiftUI Testing Strategies](https://developer.apple.com/documentation/swiftui/testing-swiftui-apps)

---

**¡Mantén la calidad con testing! 🧪✅**

Para más información técnica, consulta [Arquitectura Técnica](./Technical-Architecture) y [Guía de Desarrollo](./Development-Guide).