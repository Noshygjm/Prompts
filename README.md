# Campañas Pedí tu taxi para Transmitaxi  
### Pre-entrega #2 — Fast Prompting en Acción  
**Autor:** Guillermo Moresi  
**Curso:** Inteligencia Artificial - Generación de Prompts  
**Comisión:** 84180  

---

## 📌 Introducción

Actualmente, en la Asociación Mutual Transmitaxi Córdoba, la gestión de campañas promocionales se realiza de manera manual: los textos y artes para redes sociales y WhatsApp se crean sin un Community Manager, lo que provoca inconsistencias de tono, baja segmentación y altos tiempos de producción.  
Esto genera un menor CTR y menor conversión frente a su verdadero potencial.  

En un mercado competitivo, donde apps como Uber, DiDi y Cabify presionan con fuerte presencia digital, Transmitaxi necesita **acelerar la generación de campañas** y comunicar paridad tecnológica junto con promociones vigentes.  

### Propuesta de solución
El proyecto plantea un **flujo de trabajo asistido por IA**, combinando dos modelos:  
- **Texto → Texto (T→T):** generación automática de copys publicitarios segmentados, en formato JSON estructurado con campos (headline, body, CTA, hashtags).  
- **Texto → Imagen (T→I):** generación de banners (1080×1080) y stories (1080×1920) en estilo minimalista, alineados al copy generado.  

La IA actuará como primer borrador de las campañas y el responsable técnico será editor final, reduciendo tiempos y asegurando coherencia visual y textual.

### Viabilidad
El proyecto es **técnica y económicamente viable**, ya que:  
- La Mutual cuenta con **suscripción activa a ChatGPT Plus**, lo que habilita acceso a modelos avanzados sin restricciones significativas.  
- Hay **equipamiento informático propio**, herramientas de diseño y un responsable técnico.  
- Existen canales propios de difusión (redes sociales, WhatsApp Business).  

Esto significa que no se requiere inversión extra y que el flujo puede sostenerse en el tiempo.

---

## 🎯 Objetivos

- **General:** Automatizar la generación de campañas promocionales para Transmitaxi mediante inteligencia artificial.  
- **Específicos:**  
  - Generar copys segmentados (T→T) considerando clima, franja horaria, canal y descuento.  
  - Crear imágenes promocionales (T→I) alineadas al copy seleccionado.  
  - Implementar un flujo reproducible y escalable para campañas futuras.

---

## 🛠️ Metodología

1. **Definir inputs variables** (ej.: barrio=Alta Córdoba, clima=lluvia, horario=noche, canal=Instagram, descuento=20%).  
2. **Aplicar prompting T→T** con few-shot para obtener 3 variantes de copys.  
3. **Validar y corregir la salida** con técnicas de *Fast Prompting*: compresión de instrucciones, self-check y reintento automático.  
4. **Seleccionar un copy** y pasarlo a un prompt T→I para generar la pieza visual.  
5. **Evaluar resultados** (calidad del texto, consistencia con la imagen, costos por consulta).  

---

## ⚙️ Herramientas y Tecnologías

- **Lenguaje:** Python 3.11 + Visual Studio Code.  
- **Modelos:**  
  - GPT-4o-mini (texto).  
  - NightCafe o DALL·E (imagen).  
- **Técnicas de Fast Prompting:**  
  - Few-shot prompting (ejemplos mínimos).  
  - Compresión y reescritura de instrucciones para optimizar tokens.  
  - Autocrítica (*self-check*) y reintento automático en caso de error de formato.  
- **Gestión de entorno:**  
  - openai SDK, dotenv.  
  - GitHub (repositorio público).  

---

## 💻 Implementación (POC)

La POC en Python incluirá:  
- **CLI (`main.py`)** para ejecutar distintos casos.  
- **Prompts base (`prompts.py`)** con ejemplos few-shot.  
- **Módulo de Fast Prompting (`fast_prompting.py`)** para compresión, self-check y reintento.  
- **Cliente de IA (`llm_client.py`)** con modo MOCK si no hay API key.  
- **Cliente de imágenes (`image_client.py`)** como stub intercambiable (NightCafe/DALL·E).  

### Casos de prueba
1. **Generación de copys publicitarios (T→T):**  
   - Input: barrio=Alta Córdoba, clima=lluvia, horario=noche, canal=IG, descuento=20%.  
   - Output: JSON con 3 copys.  

2. **Generación de banners (T→I):**  
   - Input: copy seleccionado.  
   - Output: banner/story alineado al texto.  

---

## 📦 Resultados esperados

- Reducción de tiempo en la creación de campañas.  
- Mayor coherencia entre mensajes y visuales.  
- Costos controlados gracias a la optimización del prompting.  
- Un flujo replicable y escalable en Transmitaxi.  

---
