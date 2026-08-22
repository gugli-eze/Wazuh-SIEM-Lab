# 🛡️ Home Lab SIEM: Monitorización Integral con Wazuh

## 📝 Descripción
Despliegue e implementación de una infraestructura SIEM utilizando Wazuh (Manager, Indexer y Dashboard) para la ingesta, análisis de logs en tiempo real y detección de amenazas sobre endpoints monitoreados.

## 🧰 Tecnologías Utilizadas
* **SIEM:** Wazuh (Manager, Indexer, Dashboard)
* **Infraestructura:** Docker / Ubuntu Server
* **Agentes:** Wazuh Agent (Linux / Windows)
* **Ataques Simulados:** OpenSSH (Intentos de autenticación fallida)

## 📐 Arquitectura de Red y Laboratorio
* **Servidor SIEM:** Ubuntu Server (Wazuh Manager + Dashboard)
* **Agente (Víctima):** Linux Agent / Ubuntu (`10.0.2.11`)
* **Origen del Ataque:** Kali Linux (`10.0.2.6`)

---

## 🚀 Paso a Paso de Implementación

### 1. Despliegue de la Infraestructura Central Wazuh
Se levantó la pila completa de Wazuh en el servidor Linux mediante el instalador automatizado, verificando la conexión exitosa hacia la interfaz web HTTPS y el correcto funcionamiento del Indexer y Dashboard.

![Wazuh Dashboard](img/01-wazuh-dashboard.jpg)

### 2. Instalación y Registro del Agente
Se configuró y registró un agente de Wazuh en el endpoint objetivo vinculando la dirección IP del servidor central. Se validó el servicio en estado activo (`systemctl status wazuh-agent`).

### 3. Simulación de Ataque (Fuerza Bruta SSH)
Desde la máquina atacante, se lanzaron múltiples intentos fallidos de inicio de sesión SSH hacia la máquina víctima para generar registros de eventos de autenticación no autorizados.

### 4. Detección y Análisis de Eventos en Tiempo Real
Wazuh ingirió los logs de la víctima (`/var/log/auth.log`), procesó la regla de correlación de seguridad en tiempo real y disparó alertas de severidad media/alta en el panel de eventos de seguridad.

![Alertas de Seguridad](img/02-alertas-fuerza-bruta.jpg)

![Detalle del Log JSON](img/03-detalle-evento-json.jpg)

---

## 🔍 Conclusiones y Aprendizaje
* Centralización efectiva de eventos de seguridad en un entorno unificado.
* Mapeo de reglas de alerta con la matriz MITRE ATT&CK para análisis forense.
* Visibilidad de intentos de acceso no autorizados sobre los activos de la red.
