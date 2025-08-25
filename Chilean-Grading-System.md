# 🇨🇱 Sistema de Calificación Chileno

## 📚 **Contexto Educativo**

NotaLab implementa el algoritmo oficial de calificación utilizado en el sistema educativo chileno, tal como es definido por el Ministerio de Educación. Este sistema es utilizado en escuelas, colegios y universidades a lo largo de Chile para convertir puntajes brutos en notas finales.

## 🎯 **Objetivos del Sistema**

El sistema de calificación chileno busca:
- ✅ **Estandarización**: Aplicación uniforme en todas las instituciones
- ✅ **Precisión**: Cálculo exacto según normativas oficiales
- ✅ **Transparencia**: Metodología clara y comprensible
- ✅ **Flexibilidad**: Adaptable a diferentes tipos de evaluación

## 📊 **Características del Sistema**

### **Escala de Notas**
- **Nota Mínima**: 1.0 (tradicionalmente)
- **Nota Máxima**: 7.0 (tradicionalmente)
- **Nota de Aprobación**: 4.0 (60% de exigencia)
- **Precision**: Décimas (ej: 5.7, 6.2)

### **Parámetros Configurables**
- **Puntaje Máximo**: Total de puntos de la evaluación
- **Porcentaje de Exigencia**: % necesario para aprobar (típicamente 60%)
- **Rango de Notas**: Personalizable según institución
- **Incremento**: Granularidad de la escala

## 🧮 **Algoritmo de Cálculo**

### **Metodología de Dos Segmentos Lineales**

El algoritmo utiliza **dos segmentos lineales** para mapear puntajes a notas:

#### **Segmento 1: Puntaje Insuficiente (0 → Exigencia)**
```
Puntaje: 0 pts → Puntaje de Exigencia
Nota:    1.0   → 4.0 (Nota de Aprobación)
```

#### **Segmento 2: Puntaje Suficiente (Exigencia → Máximo)**
```
Puntaje: Puntaje de Exigencia → Puntaje Máximo
Nota:    4.0                  → 7.0 (Nota Máxima)
```

### **Fórmulas Matemáticas**

#### **Cálculo del Puntaje de Exigencia**
```swift
puntajeExigencia = (porcentajeExigencia / 100.0) * puntajeMaximo
```

#### **Segmento Inferior (Puntaje < Exigencia)**
```swift
nota = notaMinima + (puntaje / puntajeExigencia) * (notaAprobacion - notaMinima)
```

#### **Segmento Superior (Puntaje ≥ Exigencia)**
```swift
nota = notaAprobacion + ((puntaje - puntajeExigencia) / (puntajeMaximo - puntajeExigencia)) * (notaMaxima - notaAprobacion)
```

## 📐 **Ejemplo Práctico**

### **Parámetros de Ejemplo**
- **Puntaje Máximo**: 100 puntos
- **Exigencia**: 60%
- **Nota Mínima**: 1.0
- **Nota Máxima**: 7.0
- **Nota de Aprobación**: 4.0

### **Cálculos Paso a Paso**

#### **Puntaje de Exigencia**
```
Puntaje de Exigencia = 60% × 100 = 60 puntos
```

#### **Casos de Ejemplo**

**Caso 1: Puntaje = 30 puntos (Segmento Inferior)**
```
nota = 1.0 + (30 / 60) × (4.0 - 1.0)
nota = 1.0 + 0.5 × 3.0
nota = 1.0 + 1.5 = 2.5
```

**Caso 2: Puntaje = 60 puntos (Punto de Exigencia)**
```
nota = 4.0 + ((60 - 60) / (100 - 60)) × (7.0 - 4.0)
nota = 4.0 + (0 / 40) × 3.0
nota = 4.0 + 0 = 4.0
```

**Caso 3: Puntaje = 80 puntos (Segmento Superior)**
```
nota = 4.0 + ((80 - 60) / (100 - 60)) × (7.0 - 4.0)
nota = 4.0 + (20 / 40) × 3.0
nota = 4.0 + 0.5 × 3.0
nota = 4.0 + 1.5 = 5.5
```

## 🔢 **Redondeo Según Método Chileno**

### **Regla de Redondeo**
El sistema chileno utiliza un método específico de redondeo:

**Regla**: Si el dígito de las centésimas es **≥ 5**, redondear hacia arriba

### **Ejemplos de Redondeo**
```
5.24 → 5.2 (centésimas: 4 < 5, redondeo hacia abajo)
5.25 → 5.3 (centésimas: 5 ≥ 5, redondeo hacia arriba)
5.26 → 5.3 (centésimas: 6 ≥ 5, redondeo hacia arriba)
6.74 → 6.7 (centésimas: 4 < 5, redondeo hacia abajo)
6.75 → 6.8 (centésimas: 5 ≥ 5, redondeo hacia arriba)
```

### **Implementación en Swift**
```swift
static func redondearSegunMetodoChileno(_ nota: Double) -> Double {
    let multiplicado = nota * 100.0
    let entero = Int(multiplicado)
    let decimal = multiplicado - Double(entero)
    
    let notaRedondeada: Double
    if decimal >= 0.5 {
        notaRedondeada = (Double(entero) + 1.0) / 100.0
    } else {
        notaRedondeada = Double(entero) / 100.0
    }
    
    return Double(round(notaRedondeada * 10)) / 10.0
}
```

## 📈 **Gráfico de Distribución**

### **Representación Visual**
```
Nota
 7.0 |           ●●●●●●●●●●●
     |         ●●
 6.0 |       ●●
     |     ●●
 5.0 |   ●●
     | ●●
 4.0 ●●                      ← Punto de Exigencia (60%)
     ●●
 3.0 ●●
     ●●
 2.0 ●●
     ●●
 1.0 ●
     +────────────────────────→ Puntaje
     0   20  40  60  80  100
```

### **Características del Gráfico**
- **Linealidad**: Dos segmentos lineales distintos
- **Punto de Inflexión**: En el puntaje de exigencia
- **Pendiente Menor**: Segmento inferior (mayor esfuerzo para subir nota)
- **Pendiente Mayor**: Segmento superior (recompensa por excelencia)

## 🏫 **Aplicación en Diferentes Contextos**

### **Educación Básica y Media**
- **Exigencia Típica**: 60%
- **Escala**: 1.0 - 7.0
- **Uso**: Pruebas, trabajos, exámenes

### **Educación Superior**
- **Exigencia Variable**: 50% - 70%
- **Escala**: Puede variar (ej: 1.0 - 7.0, 1.0 - 6.0)
- **Uso**: Cursos universitarios, evaluaciones técnicas

### **Evaluaciones Estandarizadas**
- **Exigencia**: Definida por el instrumento
- **Escala**: Según estándar nacional
- **Uso**: PSU, SIMCE, etc.

## 🔧 **Configuraciones Comunes**

### **Configuración Estándar**
```
Puntaje Máximo: 100
Exigencia: 60%
Nota Mínima: 1.0
Nota Máxima: 7.0
Incremento: 1 punto
```

### **Configuración Estricta**
```
Puntaje Máximo: 100
Exigencia: 70%
Nota Mínima: 1.0
Nota Máxima: 7.0
Incremento: 1 punto
```

### **Configuración Flexible**
```
Puntaje Máximo: 50
Exigencia: 50%
Nota Mínima: 2.0
Nota Máxima: 6.0
Incremento: 0.5 puntos
```

## 📚 **Referencias y Fuentes**

### **Fuentes Oficiales**
- **Ministerio de Educación de Chile**: Normativas de evaluación
- **Decreto Supremo de Educación**: Reglamentos de calificación
- **Instituciones Educativas**: Aplicación práctica del sistema

### **Inspiración del Proyecto**
- **[escaladenotas.cl](https://escaladenotas.cl)**: Referencia de implementación
- **Comunidad Educativa**: Feedback y validación de resultados

### **Validación de Algoritmo**
- ✅ **Coherencia**: Comparación con herramientas existentes
- ✅ **Precisión**: Verificación con casos conocidos
- ✅ **Conformidad**: Alineación con estándares oficiales

## ❓ **Preguntas Frecuentes**

### **¿Por qué dos segmentos lineales?**
El diseño de dos segmentos permite:
- **Motivación**: Facilita la aprobación mínima
- **Excelencia**: Recompensa el rendimiento superior
- **Realismo**: Refleja la dificultad incremental

### **¿Es exacta la implementación?**
- ✅ **Sí**: Basada en metodología oficial
- ✅ **Verificada**: Comparada con herramientas establecidas
- ✅ **Actualizada**: Según normativas vigentes

### **¿Puedo modificar los parámetros?**
- ✅ **Flexibilidad Total**: Todos los parámetros son configurables
- ✅ **Casos de Uso**: Adaptable a diferentes instituciones
- ✅ **Validación**: La app valida rangos apropiados

### **¿Qué pasa con notas decimales?**
- ✅ **Precisión**: Cálculo con decimales completos
- ✅ **Redondeo**: Aplicación de método chileno oficial
- ✅ **Visualización**: Mostrado con una decimal (ej: 5.7)

## 🔍 **Casos Especiales**

### **Puntaje 0**
```
Resultado: Nota Mínima (típicamente 1.0)
Interpretación: Rendimiento mínimo posible
```

### **Puntaje Máximo**
```
Resultado: Nota Máxima (típicamente 7.0)
Interpretación: Rendimiento perfecto
```

### **Puntaje de Exigencia Exacto**
```
Resultado: Nota de Aprobación (típicamente 4.0)
Interpretación: Cumple exactamente con la exigencia mínima
```