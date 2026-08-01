Un **Sistema de Detección y Prevención de Intrusiones Wireless (WIDPS, por sus siglas en inglés: Wireless Intrusion Detection and Prevention System)** es una extensión de los sistemas tradicionales de detección y prevención de intrusiones (IDS/IPS), enfocada específicamente en proteger redes inalámbricas (Wi-Fi) frente a amenazas y accesos no autorizados.

---

### 🔐 ¿Qué es un WIDPS?

Un **WIDPS** monitorea, analiza y protege el entorno de redes inalámbricas en tiempo real. Su objetivo es:

- Detectar accesos no autorizados (como rogue APs o clientes intrusos).
    
- Identificar comportamientos maliciosos en el tráfico inalámbrico.
    
- Prevenir ataques inalámbricos como spoofing, sniffing, DoS, etc.
    

---

### ⚙️ Funciones principales del WIDPS

1. **Detección de intrusiones inalámbricas (WIDS):**
    
    - **Identificación de puntos de acceso no autorizados** (rogue AP).
        
    - **Detección de clientes falsos** o no autorizados.
        
    - **Alertas sobre ataques inalámbricos**, como:
        
        - Deautenticación/desasociación (DoS).
            
        - Evil twin (gemelo malicioso).
            
        - MAC spoofing.
            
        - Ataques de hombre en el medio (MITM).
            
        - Escaneo de red Wi-Fi.
            
2. **Prevención de intrusiones (WIPS):**
    
    - **Bloqueo de conexiones sospechosas o no autorizadas.**
        
    - **Desconexión automática de dispositivos maliciosos.**
        
    - **Aislamiento de puntos de acceso rogue.**
        
    - **Redirección de tráfico sospechoso para análisis.**
        
3. **Monitoreo y auditoría del espectro inalámbrico:**
    
    - Visualización de canales utilizados.
        
    - Análisis de interferencias.
        
    - Inventariado de dispositivos y puntos de acceso.
        

---

### 🛠️ Componentes del WIDPS

- **Sensores inalámbricos:** Dispositivos que escanean el aire en busca de actividad Wi-Fi (pueden ser dedicados o embebidos en APs).
    
- **Motor de detección:** Sistema que analiza el tráfico y eventos capturados para detectar intrusiones.
    
- **Sistema de gestión centralizado:** Plataforma donde se configuran políticas, se visualizan alertas y se coordinan respuestas.
    

---

### 🧠 Técnicas de detección

- **Basada en firmas:** Detecta patrones conocidos de ataques.
    
- **Basada en anomalías:** Detecta comportamientos inusuales frente al tráfico legítimo.
    
- **Basada en reglas:** Define reglas específicas según el contexto y política de seguridad.
    

---

### ✅ Ventajas del uso de WIDPS

- Proporciona **visibilidad y control sobre el entorno Wi-Fi.**
    
- Detecta dispositivos y accesos no autorizados.
    
- Ayuda a **cumplir con normativas de seguridad** (como PCI-DSS, ISO 27001).
    
- Reduce el riesgo de ataques inalámbricos.
    
- Mejora la postura general de seguridad de la red.
    

---

### ⚠️ Desafíos y limitaciones

- **Falsos positivos/negativos:** Algunos eventos pueden clasificarse erróneamente.
    
- **Cobertura limitada:** Requiere una buena distribución de sensores para un monitoreo completo.
    
- **Requiere actualización constante de firmas y reglas.**
    
- Puede generar **sobrecarga de alertas** si no se configura adecuadamente.
    

---

### 🧪 Ejemplo práctico

**Situación:** En una empresa, se detecta un AP no autorizado configurado con el mismo SSID que la red oficial.

**Respuesta del WIDPS:**

1. El sensor detecta el AP rogue.
    
2. El sistema genera una alerta.
    
3. Si está activada la prevención, bloquea las conexiones al AP rogue o desconecta a los clientes conectados.
    
4. El administrador investiga el incidente a través del sistema de gestión.
    

---

### 🧭 Conclusión

El **WIDPS** es esencial para garantizar la **seguridad en entornos inalámbricos**, especialmente en organizaciones donde la movilidad, BYOD (Bring Your Own Device) y acceso remoto son frecuentes. Su implementación permite anticiparse a amenazas que no pueden ser detectadas por los sistemas tradicionales centrados en redes cableadas.