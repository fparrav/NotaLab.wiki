# 📖 Guía de Usuario

## 🎯 **Introducción**

NotaLab es tu herramienta completa para calcular escalas de notas según el sistema educativo chileno. Esta guía te enseñará a usar todas las funcionalidades de la aplicación de manera eficiente.

## 🚀 **Primer Uso - Sistema de Onboarding**

### **Pantalla de Bienvenida**
Al abrir NotaLab por primera vez, verás:

1. **Logo Animado**: Con efecto de aparición suave
2. **Título**: "¡Bienvenido a NotaLab!"
3. **Descripción**: Breve explicación del propósito
4. **Opciones**:
   - 🎓 **"Comenzar Tutorial"**: Guía interactiva paso a paso
   - ⏭️ **"Saltar Tutorial"**: Ir directamente a la aplicación

### **Tutorial Interactivo** (Recomendado)

#### **Paso 1: Sistema Educacional Chileno**
- **Explicación**: Algoritmo oficial del Ministerio de Educación
- **Conceptos**: Dos segmentos lineales y redondeo preciso

#### **Paso 2: Configuración de Parámetros**
- **Demo Interactiva**: Ejemplo de configuración
- **Parámetros**:
  - Puntaje Máximo: 100
  - Exigencia: 60%
  - Rango de Notas: 1.0 - 7.0

#### **Paso 3: Interpretación de Resultados**
- **Visualización**: Ejemplo de escala generada
- **Códigos de Color**:
  - 🟢 **Verde**: Notas aprobatorias (≥4.0)
  - 🔴 **Rojo**: Notas reprobatorias (<4.0)

#### **Paso 4: Gestión de Perfiles**
- **Funcionalidad**: Guardar configuraciones favoritas
- **Casos de Uso**: Diferentes tipos de evaluación

## 🏠 **Pantalla Principal (ContentView)**

### **Estructura de la Interfaz**

#### **Header Section**
```
┌─────────────────────────────────┐
│    Generador de Escala de Notas │
│      Sistema Educacional Chileno│
│  Algoritmo oficial del MinEduc  │
└─────────────────────────────────┘
```

#### **Form Section - Parámetros de Configuración**

**📊 Configuración de Evaluación**

1. **Puntaje Máximo**
   - **Función**: Total de puntos de la evaluación
   - **Ejemplo**: 100 (para porcentajes), 45 (para pruebas específicas)
   - **Validación**: Debe ser > 0

2. **Porcentaje de Exigencia**
   - **Función**: % necesario para aprobar
   - **Típico**: 60% (estándar chileno)
   - **Rango**: 1% - 100%

3. **Nota Mínima**
   - **Función**: Peor nota posible
   - **Estándar**: 1.0
   - **Rango**: 1.0 - 6.9

4. **Nota Máxima**
   - **Función**: Mejor nota posible
   - **Estándar**: 7.0
   - **Rango**: 1.1 - 7.0

5. **Incremento**
   - **Función**: Granularidad de la escala
   - **Estándar**: 1 (cada punto)
   - **Opciones**: 0.5, 1, 2, 5, 10

**🎯 Validaciones en Tiempo Real**

La aplicación valida automáticamente:
- ✅ **Rangos válidos**: Todos los valores dentro de límites lógicos
- ✅ **Coherencia**: Nota máxima > nota mínima
- ✅ **Formato**: Solo números válidos

#### **Profile Management Section**

**💾 Gestión de Perfiles**

- **Guardar Configuración**: 
  - Tap "Guardar Como Perfil"
  - Ingresa nombre descriptivo
  - Confirma para almacenar

- **Cargar Perfil**:
  - Tap "Perfiles Guardados"
  - Selecciona de la lista
  - Parámetros se cargan automáticamente

- **Perfiles Comunes**:
  - 📚 **"Evaluación Estándar"**: 100pts, 60%, 1.0-7.0
  - 📝 **"Prueba Difícil"**: 100pts, 50%, 1.0-7.0
  - 🎓 **"Examen Final"**: 100pts, 70%, 1.0-7.0

#### **Action Buttons**

**🔍 Generar Escala**
- **Función**: Crear tabla completa de conversión
- **Requisito**: Formulario válido (botón azul brillante)
- **Acción**: Abre ScaleView con resultados

## 📊 **Vista de Escala (ScaleView)**

### **Funcionalidades Principales**

#### **Tabla de Conversión**
```
┌─────────┬─────────┬────────────┐
│ Puntaje │  Nota   │   Estado   │
├─────────┼─────────┼────────────┤
│   100   │   7.0   │ ✅ Aprobado │
│    99   │   6.9   │ ✅ Aprobado │
│    85   │   6.1   │ ✅ Aprobado │
│    60   │   4.0   │ ✅ Aprobado │
│    59   │   3.9   │ ❌ Reprobado│
│    30   │   2.2   │ ❌ Reprobado│
│     0   │   1.0   │ ❌ Reprobado│
└─────────┴─────────┴────────────┘
```

#### **Controles de Visualización**

**📈 Orden de Presentación**
- **Descendente** (defecto): Mejores notas primero
- **Ascendente**: Peores notas primero
- **Toggle**: Cambio instantáneo

**🎨 Códigos de Color**
- **Verde**: Notas ≥ 4.0 (aprobatorias)
- **Rojo**: Notas < 4.0 (reprobatorias)
- **Intensidad**: Varía según proximidad a límites

#### **Información de Header**
- **Configuración Aplicada**: Resumen de parámetros usados
- **Total de Entradas**: Cantidad de filas en la escala
- **Punto de Aprobación**: Puntaje mínimo para aprobar

#### **Navegación**
- **🔙 Atrás**: Volver a configuración
- **📤 Compartir**: Export de resultados (si implementado)

### **Casos de Uso Comunes**

#### **Consulta Rápida**
1. Busca tu puntaje en la columna izquierda
2. Lee la nota correspondiente en columna central
3. Verifica estado (aprobado/reprobado) por color

#### **Análisis de Distribución**
- **Zona Verde**: Observa cuántos puntajes aprueban
- **Zona Roja**: Identifica puntajes reprobatorios
- **Gradiente**: Nota cómo cambia la nota por punto

## ℹ️ **Pantalla Acerca de (AboutView)**

### **Información del Desarrollador**
- **👨‍💻 Desarrollador**: Felipe Parra (@fparrav)
- **🎯 Propósito**: Educativo y práctica en Swift
- **🙏 Agradecimientos**: escaladenotas.cl
- **🤖 Herramientas**: Asistencia con IA

### **Enlaces Útiles**
- **GitHub**: Repositorio del proyecto
- **Inspiración**: Referencia a escaladenotas.cl
- **Contacto**: Información del desarrollador

## 🛠️ **Casos de Uso Específicos**

### **Profesor Preparando Evaluación**

#### **Escenario**: Prueba de 45 preguntas
```
1. Configurar:
   - Puntaje Máximo: 45
   - Exigencia: 60%
   - Incremento: 1

2. Generar escala completa
3. Imprimir/compartir tabla
4. Usar durante corrección
```

#### **Resultado**: Escala clara para corrección rápida

### **Estudiante Verificando Nota**

#### **Escenario**: Examen obtuvo 67/100 puntos
```
1. Usar configuración estándar:
   - Puntaje Máximo: 100
   - Exigencia: 60%

2. Generar escala
3. Buscar fila "67 puntos"
4. Verificar nota: ~5.0
```

#### **Resultado**: Confirmación independiente de nota

### **Coordinador Académico**

#### **Escenario**: Estandarizar evaluaciones del departamento
```
1. Crear perfiles para diferentes tipos:
   - "Prueba Parcial": 60% exigencia
   - "Examen Final": 70% exigencia
   - "Trabajo Práctico": 50% exigencia

2. Compartir perfiles con profesores
3. Garantizar consistencia
```

#### **Resultado**: Evaluaciones estandarizadas

## 🎨 **Características de Diseño**

### **Estética Moderna**
- **Glass Effects**: Efectos de vidrio con `.ultraThinMaterial`
- **Paleta Pastel**: Colores suaves y profesionales
- **Animaciones**: Transiciones fluidas entre vistas

### **Responsive Design**
- **iPhone**: Optimizado para pantallas compactas
- **iPad**: Aprovecha espacio adicional
- **Orientación**: Funciona en portrait y landscape

### **Accesibilidad**
- **Contraste**: Colores accesibles para daltonismo
- **Texto**: Tamaños legibles
- **Navegación**: Gestos estándar de iOS

## 💡 **Tips y Trucos**

### **Configuración Rápida**
- **Usa Perfiles**: Guarda configuraciones frecuentes
- **Duplicar**: Modifica perfiles existentes para casos similares
- **Estándares**: Conoce las configuraciones típicas de tu institución

### **Verificación de Resultados**
- **Punto de Exigencia**: Siempre debe dar nota 4.0
- **Extremos**: Verifica 0 puntos = nota mínima, máximo = nota máxima
- **Redondeo**: Observa que las notas están redondeadas correctamente

### **Flujo Eficiente**
1. **Primera vez**: Completa tutorial
2. **Configuración**: Crea perfiles para casos frecuentes
3. **Uso diario**: Carga perfil → generar → consultar
4. **Verificación**: Compara con otras herramientas si hay dudas

## ❓ **Resolución de Problemas**

### **La aplicación no calcula**
- ✅ Verifica que todos los campos estén llenos
- ✅ Confirma que el botón "Generar" esté azul brillante
- ✅ Revisa que los rangos sean lógicos (máx > mín)

### **Los resultados parecen incorrectos**
- ✅ Confirma parámetros de entrada
- ✅ Verifica que el porcentaje de exigencia sea correcto
- ✅ Comprueba el redondeo chileno (centésimas ≥5 → arriba)

### **No puedo guardar perfiles**
- ✅ Asegúrate de tener un nombre válido
- ✅ Verifica que la configuración sea válida antes de guardar
- ✅ Revisa el espacio de almacenamiento del dispositivo

## 📱 **Próximos Pasos**

Ahora que dominas NotaLab:
1. **Explora**: Experimenta con diferentes configuraciones
2. **Practica**: Usa en evaluaciones reales
3. **Comparte**: Recomienda a colegas educadores
4. **Feedback**: Contribuye con sugerencias de mejora

Para más información técnica, consulta [Arquitectura Técnica](./Technical-Architecture) o [Componentes Principales](./Core-Components).