# Sistema de Monitoreo Ambiental IoT - "Sabana Centro Libre"

Bienvenidos a la Wiki oficial del proyecto **Sabana Centro Libre**. Este espacio documenta de manera técnica y estructurada la arquitectura, requerimientos, diseño de red y decisiones de ingeniería implementadas para medir la calidad del aire en la región de Sabana Centro, Cundinamarca.

## 🌍 Información General del Proyecto

* **Nombre del Proyecto:** Sistema de Monitoreo Ambiental IoT - "Sabana Centro Libre".
* **Ubicación de Implementación:** Municipios de Cota, Tabio y Tenjo (Sabana Centro, Cundinamarca, Colombia).
* **Propósito Central:** Medición de telemetría en tiempo real de material particulado (Humo/PM2.5), Temperatura y Humedad relativa utilizando una infraestructura de Red de Sensores Inalámbricos (WSN).
* **Contexto de Desarrollo:** Proyecto académico de 5to semestre del programa de Ingeniería Informática.

## 🎯 Objetivos de Diseño

El diseño de la solución IoT fue concebido para responder satisfactoriamente a las siguientes restricciones y requerimientos de la ingeniería moderna de telecomunicaciones:
1. **Bajo Consumo de Ancho de Banda:** Priorización de despliegue sobre zonas con infraestructura de comunicaciones limitada.
2. **Escalabilidad:** Capacidad para incorporar nuevos municipios sin rediseñar el core del sistema.
3. **Procesamiento Distribuido (Edge Computing):** Descargar la labor de formateo y validación de datos del servidor principal y enviarlo a los bordes de la red (SBCs).

## 🗂 Estructura de la Documentación

Navega a través de las diferentes secciones de nuestra Wiki para comprender a profundidad las etapas vitales y las características innovadoras de este ecosistema IoT:

* [1. Evolución del Diseño](1.-Evolucion-del-Diseño)
* [2. Arquitectura Global IoT](2.-Arquitectura-IoT)
* [3. Estructura de Software y Protocolos](3.-Software-y-Protocolos)
* [4. Innovación y Edge Computing](4.-Innovacion-y-Edge-Computing)
* [5. Pruebas y Validación](5.-Validacion-y-Pruebas)
* [6. Referencias Bibliográficas](6.-Referencias)

> **Nota sobre recursos gráficos:** A lo largo de esta documentación se hace referencia a varios diagramas de bloques y topologías de red. Estos archivos gráficos se encuentran alojados en la carpeta `/imagenes` del repositorio principal de GitHub.

![Banner IoT](https://raw.githubusercontent.com/Firewallrbn/AirQuality-WSN-Sabana/main/imagenes/banner.png) *Diagrama o imagen representativa del ecosistema IoT.*
