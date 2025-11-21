# 🌐 Fundamentos de Telecomunicaciones - Multiplexación por División de Tiempo

Plataforma educativa interactiva completa para aprender los conceptos fundamentales de la **Multiplexación por División de Tiempo (TDM)** con dos modalidades: síncrona y asíncrona. Incluye animaciones en tiempo real, controles intuitivos y diseño moderno.

## 📁 Estructura de Archivos

```
ANIMACIONVALVERDE/
├── 🏠 home.html              # 🎯 Página principal (Portal de acceso)
├── 🎨 home-styles.css        # Estilos de la página principal
├── 📄 index.html             # 🔄 TDM Síncrono (Aplicación principal)
├── 🎨 styles.css             # Estilos para TDM Síncrono
├── ⚙️ script.js              # Lógica principal (legacy)
├── ⚛️ react-animation.js     # Lógica React para TDM Síncrono
├── 🎨 react-styles-modern.css# Estilos React para TDM Síncrono
├── 📄 atdm.html              # ⚡ TDM Asíncrono (Aplicación secundaria)
├── 🎨 atdm-styles.css        # Estilos para TDM Asíncrono
├── ⚛️ atdm-animation.js      # Lógica React para TDM Asíncrono
└── 📄 README.md              # 📖 Documentación del proyecto
```

## 🚀 ¿Cómo Empezar?

### 1. **Página Principal** 🏠
- **Archivo**: `home.html`
- **Función**: Portal de acceso a ambas aplicaciones
- **Características**:
  - Comparación visual entre síncrono y asíncrono
  - Guía de aprendizaje sugerida
  - Estadísticas y características de cada sistema

### 2. **TDM Síncrono** 🔄
- **Archivo**: `index.html`
- **Descripción**: Multiplexación con intervalos de tiempo fijos
- **Acceso**: Desde `home.html` o directamente
- **Características**:
  - Intervalos predefinidos para cada canal
  - Sistema predecible y ordenado
  - Ideal para aprendizaje básico
  - Tramas que permanecen visibles al terminar

### 3. **TDM Asíncrono** ⚡
- **Archivo**: `atdm.html`
- **Descripción**: Multiplexación dinámica con prioridades
- **Acceso**: Desde `home.html` o directamente
- **Características**:
  - Los canales transmiten solo cuando tienen datos
  - Sistema de colas y priorización
  - Mayor eficiencia en el uso del ancho de banda
  - Visualización de solicitudes pendientes

## ✨ Características Principales

### 🎨 **Diseño Profesional**
- Interfaz moderna con gradientes y animaciones suaves
- Diseño responsive para todos los dispositivos
- Portal principal intuitivo con navegación clara
- Animaciones fluidas con GSAP y CSS3

### 🎛️ **Controles Interactivos**
- **Número de canales**: 2-8 canales configurables
- **Velocidad de animación**: ajustable desde 100ms hasta 2 segundos
- **Datos personalizados**: ingresa tus propios datos para visualizar
- **Opciones de visualización**: cuadrícula, etiquetas, efectos de sonido

### 📊 **Visualización Completa**
- **Canales de entrada/ salida**: muestra datos individuales
- **Multiplexores (MUX/DEMUX)**: animación del proceso
- **Señal multiplexada**: canvas en tiempo real
- **Indicador de time slots**: muestra qué canal está activo
- **Estadísticas en tiempo real**: tasa de transferencia, bytes procesados

### 🔊 **Características Adicionales**
- Efectos de sonido opcionales
- Exportación de configuración
- Atajos de teclado
- Tabs informativos con teoría y ejemplos

## 🚀 Instalación y Uso

### Opción 1: Abrir directamente
1. Descarga los archivos del proyecto
2. Abre `index.html` en tu navegador web
3. ¡Listo para usar!

### Opción 2: Servidor local
```bash
# Clona el repositorio
git clone [URL-del-repositorio]

# Entra al directorio
cd AnimacionValverde

# Inicia un servidor local (opcional pero recomendado)
python -m http.server 8000
# o con Node.js
npx http-server

# Abre http://localhost:8000 en tu navegador
```

## 🎮 Cómo Usar

### 1. **Configurar Canales**
- Usa el deslizador "Número de Canales" para seleccionar entre 2-8 canales
- Ingresa tus datos en el campo "Datos de Entrada" (separados por comas)

### 2. **Ajustar Animación**
- Controla la velocidad con el deslizador "Velocidad de Animación"
- Activa/desactiva opciones de visualización según prefieras

### 3. **Iniciar Animación**
- Presiona "Iniciar Animación" para comenzar
- Usa "Pausar" para detener temporalmente
- "Reiniciar" vuelve al estado inicial

### 4. **Observar el Proceso**
- Los canales se activan secuencialmente (Time Division)
- El multiplexor selecciona un canal a la vez
- La señal compuesta se muestra en el canvas
- Los datos se reconstruyen en los canales de salida

## 🎯 Conceptos Técnicos Visualizados

### **Time Division Multiplexing (TDM)**
La aplicación demuestra cómo TDM permite compartir un medio de transmisión:

1. **Time Slots**: Cada canal tiene un intervalo de tiempo exclusivo
2. **Ciclos**: Los time slots se repiten secuencialmente
3. **Sincronización**: MUX y DEMUX deben estar sincronizados
4. **Eficiencia**: Uso óptimo del ancho de banda

### **Componentes Visualizados**
- **Canales de Entrada**: Fuentes de datos originales
- **Multiplexor (MUX)**: Combina los canales
- **Señal Multiplexada**: Flujo único de datos
- **Demultiplexor (DEMUX)**: Separa los canales
- **Canales de Salida**: Datos reconstruidos

## ⌨️ Atajos de Teclado

| Tecla | Función |
|-------|---------|
| `Espacio` | Iniciar/Pausar animación |
| `Ctrl + R` | Reiniciar animación |
| `Ctrl + S` | Exportar configuración |

## 🎨 Personalización

### **Modificar Colores**
Edita las variables CSS en `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #10b981;
    --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### **Agregar Nuevas Animaciones**
El sistema usa GSAP para animaciones avanzadas:
```javascript
// Ejemplo de nueva animación
gsap.to(element, {
    scale: 1.2,
    rotation: 360,
    duration: 0.5,
    ease: "power2.inOut"
});
```

### **Extender Funcionalidad**
La arquitectura modular permite agregar fácilmente:
- Nuevos tipos de multiplexación
- Algoritmos de scheduling
- Protocolos de comunicación
- Métricas adicionales

## 🛠️ Tecnologías Utilizadas

### **Frontend**
- **HTML5**: Estructura semántica moderna
- **CSS3**: Animaciones, Grid, Flexbox, Variables CSS
- **JavaScript ES6+**: Lógica de animación y control

### **Librerías Externas**
- **Google Fonts**: Tipografía Inter
- **Font Awesome**: Iconos vectoriales
- **Chart.js**: Gráficos y visualizaciones
- **GSAP**: Animaciones avanzadas
- **Animate.css**: Animaciones predefinidas

### **APIs Navegador**
- **Canvas API**: Dibujo de señales en tiempo real
- **Web Audio API**: Efectos de sonido
- **Clipboard API**: Compartir configuraciones
- **Local Storage**: Guardar preferencias

## 📱 Compatibilidad

### **Navegadores Soportados**
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### **Dispositivos**
- ✅ Desktop (Windows, macOS, Linux)
- ✅ Tablets (iPad, Android Tablets)
- ✅ Smartphones (iOS, Android)

## 🎓 Uso Educativo

Esta herramienta es ideal para:

### **Estudiantes de**
- Ingeniería de Telecomunicaciones
- Redes de Computadoras
- Sistemas Digitales
- Comunicaciones

### **Conceptos que enseña**
- Multiplexación en telecomunicaciones
- Gestión de ancho de banda
- Sincronización de sistemas
- Procesamiento digital de señales

## 🔄 Ejemplos de Configuración

### **Telefonía Digital**
```
Número de Canales: 4
Datos de Entrada: "VOZ1,VOZ2,VOZ3,VOZ4"
Velocidad: 500ms
```

### **Transmisión de Datos**
```
Número de Canales: 8
Datos de Entrada: "DATA1,DATA2,DATA3,DATA4,DATA5,DATA6,DATA7,DATA8"
Velocidad: 200ms
```

### **Video Streaming**
```
Número de Canales: 3
Datos de Entrada: "AUDIO,VIDEO,CONTROL"
Velocidad: 100ms
```

## 🚀 Mejoras Futuras

### **Próximas Características**
- [ ] Multiplexación por división de frecuencia (FDM)
- [ ] Multiplexación por división de código (CDM)
- [ ] Simulación de ruido y errores
- [ ] Protocolos de corrección de errores
- [ ] Modo de comparación (TDM vs FDM)
- [ ] Exportación a video

### **Mejoras Técnicas**
- [ ] WebAssembly para mejor rendimiento
- [ ] WebGL para visualizaciones 3D
- [ ] PWA para instalación offline
- [ ] API para integración externa

## 📄 Licencia

Este proyecto está bajo la **Licencia MIT**. Puedes usarlo, modificar y distribuir libremente.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas!

1. **Fork** el proyecto
2. Crea una rama (`git checkout -b feature/mejora-asombrosa`)
3. Commit tus cambios (`git commit -m 'Añadir mejora asombrosa'`)
4. Push a la rama (`git push origin feature/mejora-asombrosa`)
5. Abre un Pull Request

## 📞 Contacto

- **Autor**: Animación Valverde Studio
- **Email**: contacto@animacionvalverde.com
- **Web**: https://animacionvalverde.com

---

⭐ **Si te gusta este proyecto, no olvides darle una estrella!** ⭐