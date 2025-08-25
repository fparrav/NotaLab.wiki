# ⚙️ Instalación y Configuración

## 📋 **Prerrequisitos**

Antes de configurar NotaLab, asegúrate de que tu entorno cumple con los siguientes requisitos:

- 🖥️ **macOS**: Dispositivo Mac con procesador Apple Silicon (M1/M2/M3) o Intel
- 🛠️ **Xcode**: Xcode 16.4.0 o superior (recomendado)
- 📱 **iOS Target**: iOS 16.0 mínimo para deployment
- ⚡ **Swift**: Compatibilidad con Swift 6
- 👤 **Cuenta**: Apple ID gratuito para simulador; cuenta de desarrollador para dispositivo físico

## 🚨 **Nota Importante sobre project.pbxproj**

**⚠️ Limitación conocida**: El archivo `project.pbxproj` incluido es un placeholder y NO es compatible con versiones actuales de Xcode. Esto es una limitación esperada ya que los archivos de proyecto Xcode requieren configuración compleja que normalmente genera Xcode.

## 📥 **Instalación Paso a Paso**

### 1. **Clonar el Repositorio**

```bash
git clone <repository-url>
cd NotaLab
```

### 2. **Crear Nuevo Proyecto Xcode**

1. **Abrir Xcode**
2. **Crear nuevo proyecto**:
   - Selecciona "Create a new Xcode project"
   - Elige "iOS" → "App"
   - Configura:
     - **Product Name**: `NotaLab`
     - **Interface**: `SwiftUI`
     - **Language**: `Swift`
     - **Use Core Data**: `Desactivado`
     - **Include Tests**: `Activado` (recomendado)

### 3. **Configurar Proyecto**

#### **Configuración Básica**
- **Bundle Identifier**: `com.tuusuario.notalab.app2024` (personaliza con tu usuario)
- **Deployment Target**: `iOS 16.0` o superior
- **Swift Language Version**: `Swift 6`

#### **Configuración de Build Settings**
- **Enable experimental feature**: `DebugDescriptionMacro`
- **Swift Optimization Level**: `-O` (Release), `-Onone` (Debug para previews)

### 4. **Reemplazar Archivos del Proyecto**

#### **Archivos Core (Obligatorios)**
Copia estos archivos desde el repositorio clonado al nuevo proyecto:

```
📁 Archivos principales:
├── NotaLabApp.swift          → Reemplaza App.swift generado
├── ContentView.swift         → Reemplaza ContentView.swift generado
├── ScaleView.swift          → Agregar nuevo
├── NotaCalculadora.swift    → Agregar nuevo
├── ModernUIComponents.swift → Agregar nuevo
└── Info.plist               → Reemplaza existente
```

#### **Archivos de Onboarding**
```
📁 Sistema de Onboarding:
├── OnboardingManager.swift
├── WelcomeView.swift
├── TutorialView.swift
└── AboutView.swift
```

#### **Archivos de Gestión de Perfiles**
```
📁 Gestión de perfiles:
├── ProfileManager.swift
├── ProfileManagementViews.swift
└── ConfigurationProfile.swift
```

#### **Archivos Legacy (Opcionales)**
```
📁 Para compatibilidad:
├── AppDelegate.swift
└── SceneDelegate.swift
```

### 5. **Agregar Assets**

1. **Reemplaza** la carpeta `Assets.xcassets` completa
2. **Verifica** que el AppIcon esté correctamente configurado
3. **Confirma** que todos los recursos estén referenciados

### 6. **Configurar References en Xcode**

⚠️ **Paso Crítico**: Asegúrate de que todos los archivos estén agregados al target principal:

1. **Selecciona todos los archivos .swift** en el Project Navigator
2. **Verifica Target Membership** en el inspector
3. **Confirma** que estén marcados para el target principal "NotaLab"

## 🔧 **Comandos de Construcción**

### **Construcción desde Xcode**
```bash
# Compilar y ejecutar
Cmd + R

# Solo compilar
Cmd + B

# Limpiar build
Cmd + Shift + K
```

### **Construcción desde Terminal**
```bash
# Compilar para simulador
xcodebuild -project NotaLab.xcodeproj \
           -scheme NotaLab \
           -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
           build

# Ejecutar tests
xcodebuild test -project NotaLab.xcodeproj \
                -scheme NotaLab \
                -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest'
```

## 🎯 **Configuración de Simuladores Soportados**

- **iPhone**: iPhone 14, 15, 16 series
- **iPad**: iPad Air, iPad Pro (todas las variantes)
- **OS Versions**: iOS 16.0 - 18.6+

## ✅ **Verificación de Instalación**

### **Checklist de Verificación**

- [ ] ✅ Proyecto compila sin errores
- [ ] ✅ Simulador muestra la aplicación
- [ ] ✅ Sistema de onboarding funciona
- [ ] ✅ Cálculo de notas produce resultados
- [ ] ✅ Navegación entre vistas funciona
- [ ] ✅ Assets y iconos se cargan correctamente

### **Test de Funcionalidad Básica**

1. **Pantalla de Bienvenida**: Debe aparecer en primer uso
2. **Formulario Principal**: Permite ingresar datos
3. **Cálculo**: Genera escala de notas correctamente
4. **Navegación**: Transiciones suaves entre vistas

## 🐛 **Resolución de Problemas Comunes**

### **Error: "Cannot find [Component] in scope"**
**Solución**: Verificar que el archivo está agregado al target del proyecto

### **Error de Compilación en Swift 6**
**Solución**: Verificar configuración de concurrency y actor isolation

### **Previews no funcionan**
**Solución**: Cambiar Swift Optimization Level a `-Onone` en Debug

### **Assets no cargan**
**Solución**: Verificar que Assets.xcassets está correctamente referenciado

## 🔍 **Siguiente Paso**

Una vez completada la instalación, consulta la [Guía de Usuario](./Usage-Guide) para aprender a usar la aplicación.

## 📞 **Soporte**

Si encuentras problemas durante la instalación:
1. Consulta [FAQ](./FAQ)
2. Revisa [Issues conocidos](./Known-Issues)
3. Consulta la [Guía de Desarrollo](./Development-Guide)