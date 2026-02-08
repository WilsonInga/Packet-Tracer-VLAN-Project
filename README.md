# VLAN Network Design

Simulación de una red empresarial segmentada mediante VLANs, con enrutamiento, acceso remoto y soporte para dispositivos cableados, inalámbricos e IoT, desarrollada en Cisco Packet Tracer.

---

## 🖼️ Topología de Red

![Topología de la Red](topologia.png)

---

## 📌 Descripción

Este proyecto muestra el diseño e implementación de una infraestructura de red empresarial orientada a la segmentación lógica, seguridad y escalabilidad.  
Se utilizan VLANs para separar tipos de tráfico, junto con enrutamiento entre redes, servidores internos y acceso remoto administrativo.

---

## 🎯 Objetivos

- Implementar segmentación de red mediante VLANs.  
- Permitir comunicación entre VLANs.  
- Simular servicios internos (Web e IoT).  
- Configurar acceso remoto (SSH y Telnet).  
- Aplicar un esquema de direccionamiento IP estructurado.

---

## 🏗️ Arquitectura

La red está organizada de la siguiente manera:

| VLAN | Función | Red |
|-----|--------|-----|
| VLAN 10 | Servidores | 10.13.0.192/28 |
| VLAN 20 | IoT (sensores y lámparas) | 10.13.0.160/27 |
| VLAN 40 | Red inalámbrica | 10.13.0.128/27 |
| VLAN 100 | Usuarios cableados | 10.13.0.0/25 |
| VLAN 1 | Administración | 10.13.0.220/30 |

Componentes principales:

- Switches Cisco 2960  
- Routers Cisco 2911  
- Servidores Web e IoT  
- PCs, laptops y Access Point  
- Enlace WAN hacia ISP  

---

## 🔐 Seguridad

- Acceso a switches mediante **SSH**.  
- Acceso al router principal mediante **Telnet**.  
- Separación del tráfico mediante VLANs.

---

## ⚙️ Tecnologías Utilizadas

- Cisco Packet Tracer  
- VLAN  
- Enrutamiento estático  
- SSH y Telnet  
- Direccionamiento IP  

---

## ▶️ Uso

1. Abrir el archivo `.pkt` en Cisco Packet Tracer.  
2. Encender los dispositivos.  
3. Probar conectividad con `ping`.  
4. Verificar acceso remoto por SSH y Telnet.

---

## 👤 Autor

**Wilson Inga**
