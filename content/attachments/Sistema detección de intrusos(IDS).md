**Definición general**  
Los Sistemas de Detección de Intrusos (IDS) son herramientas que monitorizan el tráfico de red o actividades en sistemas para detectar comportamientos sospechosos o ataques.  
**Utilidad:** Como técnico en ciberseguridad, el IDS es una herramienta fundamental para identificar posibles amenazas en tiempo real. Te ayuda a detectar intrusiones que podrían pasar desapercibidas, permitiéndote actuar antes de que se produzcan daños graves.

---

**Tipos de IDS**

1. **IDS basados en red (NIDS)**
    
    - Monitorizan el tráfico en segmentos de red.
        
    - Detectan ataques dirigidos a varios dispositivos o patrones sospechosos en la red.  
        **Utilidad:** En tu día a día, te permiten vigilar el tráfico que pasa por la red corporativa, detectando ataques que intentan propagarse o infiltrarse.
        
2. **IDS basados en host (HIDS)**
    
    - Se instalan en dispositivos individuales (servidores, PCs).
        
    - Analizan cambios en archivos, procesos y registros del sistema.  
        **Utilidad:** Te ayudan a vigilar cada servidor o equipo crítico para detectar intrusiones internas o malware que afecta directamente al equipo.
        

---

**Métodos de detección**

- **Detección basada en firmas**
    
    - Busca patrones específicos de ataques conocidos.  
        **Utilidad:** Es muy útil para detectar amenazas comunes y conocidas rápidamente, pero necesitas mantener la base de datos actualizada para no quedarte sin protección ante ataques nuevos.
        
- **Detección basada en anomalías**
    
    - Detecta comportamientos inusuales o desconocidos.  
        **Utilidad:** Te permite descubrir ataques nuevos o desconocidos que no tienen firma, aunque puede generar falsos positivos que tendrás que analizar para descartar errores.
        

---

**Funcionamiento básico**

- Analiza tráfico o eventos en tiempo real.
    
- Compara con reglas o patrones definidos.
    
- Genera alertas cuando detecta algo sospechoso.
    
- Puede integrarse con firewalls y sistemas de respuesta.  
    **Utilidad:** Esta función es la base de la vigilancia continua. En tu trabajo, las alertas de IDS serán una de las primeras señales de que algo va mal y requieren tu atención para investigar y responder.
    

---

**Ventajas**

- Visibilidad sobre ataques y actividades maliciosas.
    
- Permiten respuestas rápidas para mitigar daños.
    
- Mejoran la seguridad general de la organización.  
    **Utilidad:** Como técnico, tendrás una herramienta que te ayuda a anticipar ataques y proteger activos digitales, facilitando tu labor de mantener la red segura.
    

---

**Desventajas y desafíos**

- Pueden generar muchos falsos positivos, lo que consume tiempo.
    
- Requieren configuración y mantenimiento constante para ser efectivos.
    
- No bloquean ataques, solo los detectan (para bloquear hay que usar sistemas IPS).
    
- Consumen recursos y pueden necesitar hardware potente.  
    **Utilidad:** Es importante que aprendas a configurar bien el IDS para reducir falsos positivos y a interpretar las alertas correctamente para no perder tiempo con incidentes falsos o menores.
    

---

**Integración con otros sistemas**

- Trabajan junto con firewalls, sistemas IPS y sistemas SIEM para dar una protección integral.  
    **Utilidad:** En tu día a día, entender cómo se integran estos sistemas te permitirá crear defensas más efectivas y responder mejor ante incidentes de seguridad.