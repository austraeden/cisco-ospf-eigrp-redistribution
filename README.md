## 🌐 Implementación de Red Híbrida con OSPF Multi-Área, EIGRP y Redistribución
Diseño, configuración y aseguramiento de una topología empresarial en Cisco Packet Tracer que interconecta múltiples subredes mediante enrutamiento dinámico híbrido (OSPF y EIGRP), segmentación con VLAN de administración y redistribución mutua en router de frontera (ASBR).

## 🏗️ Arquitectura de la Red
* **Dominio OSPF (Proceso 1):**
  * **Área 0 (Backbone):** Enlace WAN `8.9.10.0/30` entre Router 1 (`router-id 1.1.1.1`) y Router 2 (`router-id 2.2.2.2`).
  * **Área 1:** Subredes LAN `10.10.10.0/24` (PC1) y `20.20.20.0/24` (PC2) conectadas a Router 1.
* **Dominio EIGRP:**
  * Enlace WAN `11.12.13.0/30` entre Router 2 y Router 3, junto a las subredes LAN `30.30.30.0/24` (PC4) y `40.40.40.0/24` (PC3).
* **Frontera y Redistribución (Router 2):**
  * Redistribución bidireccional entre OSPF y EIGRP (`redistribute eigrp 100 subnets` y `redistribute ospf 1 metric ...`) garantizando conectividad total de extremo a extremo sin rutas estáticas.
* **Seguridad y Capa 2:**
  * Contraseñas cifradas (`service password-encryption`, `enable secret`), aseguramiento de líneas Consola y VTY, banners MOTD y **VLAN 99** configurada para administración en los switches Cisco 2960.


##📋 Direccionamiento de Subredes
| **Segmento - Zona** |	**Protocolo - Área** | **Dirección de Red**  |	**Máscara** | **Dispositivos**  |
| :--- | :--- | :--- | :--- | :--- |
| LAN 1 (Switch 1) | OSPF — Área 1 | 10.10.10.0/24 | 255.255.255.0 | PC1, Switch1, R1
| LAN 2 (Switch 0) | OSPF — Área 1 | 20.20.20.0/24 | 255.255.255.0 | PC2, Switch0, R1
| WAN R1 ↔ R2 |	OSPF — Área 0 |	8.9.10.0/30 | 255.255.255.252 |	R1, R2
| WAN R2 ↔ R3 |	EIGRP |	11.12.13.0/30 |	255.255.255.252 |	R2, R3
| LAN 3 (Switch 2) |	EIGRP |	30.30.30.0/24 |	255.255.255.0 |	PC4, Switch2, R3
| LAN 4 (Switch 3) |	EIGRP |	40.40.40.0/24 |	255.255.255.0 |	PC3, Switch3, R3


## 📸 Evidencias de Configuración y Pruebas
•  Topología Lógica Implementada

•  Tabla de Enrutamiento con Redistribución (Router 2)

•  Pruebas de Conectividad Extremo a Extremo (ping y tracert)
