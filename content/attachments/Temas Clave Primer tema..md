## 1. 🔐 **Control de Accesos: Identidad y Autenticación**

### 🧠 Resumen:

Se refiere al proceso para verificar que una persona es quien dice ser (**identidad**) y permitirle el acceso solo si cumple las condiciones (**autenticación**). Es la primera barrera de seguridad.

### 🧪 Ejemplos prácticos:

- Inicio de sesión con usuario + contraseña + código enviado al móvil (MFA).
    
- Tarjetas de acceso RFID para entrar a oficinas.
    

### 🛠️ Herramientas:

- **Auth0 / Okta** – plataformas de identidad y acceso empresarial.
    
- **FreeIPA** – control de accesos en Linux.
    
- **Microsoft Active Directory** – en entornos Windows.
    

---

## 2. 🧱 **Firewall: Tipos, Funcionamiento, Políticas, Integración**

### 🧠 Resumen:

Un firewall es un filtro entre redes. Controla el tráfico entrante/saliente según reglas predefinidas. Puede ser de red o personal.

**Tipos**:

- _Packet filtering_ – básico, analiza IPs y puertos.
    
- _Stateful_ – guarda estados de conexión.
    
- _Proxy firewall_ – intermedia el tráfico.
    
- _Next-Gen (NGFW)_ – incluye IDS, antivirus, filtrado de contenido.
    

### 🧪 Ejemplos prácticos:

- Bloquear todo tráfico externo excepto puertos 80 (HTTP) y 443 (HTTPS).
    
- Detectar y bloquear tráfico a direcciones IP maliciosas.
    

### 🛠️ Herramientas:

- **pfSense** – firewall de código abierto.
    
- **Cisco ASA** – firewall empresarial.
    
- **iptables** (Linux) – configuración avanzada de reglas.
    
- **UFW** – firewall sencillo para Ubuntu.
    

---

## 3. 📉 **Monitorización**

### 🧠 Resumen:

Consiste en vigilar el sistema continuamente para detectar comportamientos anómalos. Informa, alerta y registra eventos relevantes.

**Componentes**:

- Agentes, dashboards, alertas, bases de datos de logs.
    
- SIEM (Security Information and Event Management).
    

### 🧪 Ejemplos prácticos:

- Detectar múltiples intentos de inicio de sesión fallido.
    
- Alertar si un archivo del sistema fue modificado inesperadamente.
    

### 🛠️ Herramientas:

- **Wazuh** – SIEM + HIDS.
    
- **Zabbix / Nagios** – monitorización de red y servicios.
    
- **Splunk / ELK Stack (Elasticsearch + Logstash + Kibana)** – análisis de logs.
    

---

## 4. 🧠 **Inteligencia en Ciberseguridad**

### 🧠 Resumen:

La inteligencia se basa en recolectar y analizar información para anticipar ataques y tomar decisiones informadas.

**Tipos**:

- **Táctica**: IOC (Indicadores de compromiso), malware.
    
- **Operacional**: campañas de amenazas activas.
    
- **Estratégica**: visión general y tendencias futuras.
    

### 🧪 Ejemplos prácticos:

- Detectar que una IP aparece en listas negras.
    
- Analizar si un malware afecta a tu industria antes de que llegue.
    

### 🛠️ Herramientas:

- **MISP (Malware Information Sharing Platform)** – intercambio de amenazas.
    
- **AlienVault OTX** – fuente de inteligencia gratuita.
    
- **ThreatConnect, Recorded Future** – inteligencia empresarial.
    

---

## 5. 🛡️ **Seguridad lógica / Defensa en profundidad**

### 🧠 Resumen:

Se refiere al uso de **múltiples capas** de defensa para proteger los sistemas. Así, si una capa falla, otra actúa como respaldo.

**Capas comunes**:

- Firewall → Antivirus → Contraseñas → Cifrado → Backups → Autenticación MFA → Monitorización.
    

### 🧪 Ejemplos prácticos:

- Una empresa combina firewall, antivirus, copias de seguridad automáticas y segmentación de red para protegerse.
    

### 🛠️ Herramientas:

- **ESET / Bitdefender / CrowdStrike** – protección endpoint.
    
- **Veracrypt** – cifrado.
    
- **Veeam / Duplicati** – copias de seguridad.
    

---

## 6. 💾 **Protección de Datos y Confidencialidad**

### 🧠 Resumen:

Consiste en garantizar que la información sensible solo sea accesible a quien debe tenerla. Es clave para cumplir con leyes como el RGPD.

**Técnicas**:

- Cifrado, tokenización, control de accesos, auditorías, políticas de retención.
    

### 🧪 Ejemplos prácticos:

- Base de datos de clientes cifrada.
    
- Solo el departamento de RRHH puede ver los salarios.
    

### 🛠️ Herramientas:

- **GnuPG / OpenSSL** – cifrado.
    
- **BitLocker / FileVault** – cifrado de disco.
    
- **VeraCrypt** – cifrado de archivos o volúmenes.
    

---

## 7. 🏛️ **Seguridad física: Riesgos y medidas**

### 🧠 Resumen:

Aunque es menos “digital”, es crucial. Trata de prevenir accesos físicos no autorizados a equipos o instalaciones.

**Riesgos comunes**:

- Robo, vandalismo, incendios, sabotaje.
    

**Medidas**:

- Cámaras, tarjetas de acceso, cerraduras biométricas, alarmas, control ambiental (temperatura, humedad).
    

### 🧪 Ejemplos prácticos:

- Cerradura biométrica en la sala de servidores.
    
- Cámaras con grabación continua en pasillos críticos.
    

### 🛠️ Herramientas:

- **ZKTeco / Hikvision** – control de accesos y videovigilancia.
    
- **Sistemas de alarmas Ajax / Ajax Systems**.
    

---

## 8. 📦 **Cadena de suministro**

### 🧠 Resumen:

Implica evaluar y protegerse de los riesgos que provienen de software/hardware de terceros. Si un proveedor se compromete, tú también puedes estar en peligro.

**Riesgos**:

- Software contaminado (ej. SolarWinds).
    
- Hardware con puertas traseras.
    
- Falta de visibilidad sobre procesos de terceros.
    

### 🧪 Ejemplos prácticos:

- Un proveedor de actualizaciones introduce un malware sin saberlo.
    
- Un componente chino enrutador viene con backdoors.
    

### 🛠️ Herramientas:

- **SPARTA / OpenSCAP** – auditoría de configuraciones.
    
- **SBOM** (Software Bill of Materials) – listas de componentes en software.
    
- **Dependabot (GitHub)** – alerta sobre librerías con vulnerabilidades.