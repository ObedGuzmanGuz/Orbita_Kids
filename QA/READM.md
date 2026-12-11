<div align="center">

<img align="left" src="../Logos/Studio_Blamco.jpg" width="90" alt="Órbita Studio"/>
<img align="right" src="../Logos/Kid_Blanco.jpg" width="80" alt="Órbita Kids"/>

<br>

# 🪐 ` Ó R B I T A · K I D S ` 

###  CREAMOS EXPERIENCIAS QUE INSPIRAN 

<br>

#  QA · PRUEBAS DE MONITOREO

**ENTREGABLES DE CALIDAD · APP MÓVIL & SERVIDOR DE AUTENTICACIÓN**

<br>

<img src="https://img.shields.io/badge/ÁREA-QA-7957D5?style=for-the-badge" />
<img src="https://img.shields.io/badge/GRAFANA-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
<img src="https://img.shields.io/badge/PROMETHEUS-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/KEYCLOAK-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white" />
<img src="https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/FLUTTER-02569B?style=for-the-badge&logo=flutter&logoColor=white" />

<br><br>

###  PRUEBA · REGISTRA · MEJORA

</div>


<div align="center">

##  BIENVENIDO AL CENTRO DE CALIDAD DE ÓRBITA KIDS

*Comprobamos que lo que ocurre en la app se vea y se proteja como debe.*

</div>

##  01. Acerca del módulo

El módulo de **QA de Órbita Kids** reúne las pruebas de calidad del monitoreo con Grafana, Prometheus, Loki y Keycloak.

Su propósito es comprobar que lo que ocurre en la aplicación móvil (entradas, misiones, grupos, actividades, errores y consumo del teléfono) se vea en los paneles de Grafana, y que Keycloak registre inicios de sesión y bloqueos de cuenta.

##  02. Objetivo del módulo

Verificar que el monitoreo funcione de forma confiable, dejando evidencia clara de cada prueba y un registro ordenado de los defectos encontrados.

Los principales objetivos son:

- **Cobertura:** ejecutar casos que representen el uso real de la app.
- **Evidencia:** respaldar cada resultado con capturas o video.
- **Trazabilidad:** registrar cada defecto con pasos para repetirlo.
- **Repetibilidad:** permitir que cualquier persona del equipo repita las pruebas.
- **Privacidad:** comprobar que no se registren contraseñas ni datos personales.

##  03. Entorno de pruebas

| Dato | Valor |
|---|---|
| **Teléfono** | 2303CRA44A (físico, Android) |
| **Modo de la app** | Demo; casos 12 y 13 con Keycloak |
| **Monitoreo** | Docker en laptop (Grafana, Prometheus, Loki, Alloy, Keycloak) |
| **Fechas** | 7 y 8 de diciembre de 2026 |
| **Tester** | Citlalli Pérez Dionicio |

---

<div align="center">

##  04. ARQUITECTURA DEL MONITOREO

*Cómo viajan los datos desde la app hasta los paneles.*

</div>

```mermaid
flowchart LR
    A[App móvil<br>Faro] --> B[Alloy<br>:12347]
    B --> C[Loki]
    C --> G[Grafana<br>:3000]
    K[Keycloak<br>:8080] --> M[Métricas<br>:9000]
    M --> P[Prometheus]
    P --> G
```

- **Grafana** muestra los dashboards.
- **Prometheus** guarda las métricas de Keycloak.
- **Alloy** recibe lo que manda la app y lo guarda en **Loki**.

---

<div align="center">

##  05. CONTENIDO DE LA CARPETA

*Dónde encontrar cada entregable.*

</div>

| Elemento | Descripción |
|---|---|
| 📋 `plan-de-pruebas.md` | Casos a ejecutar, con su resultado esperado. |
| 📊 `resultados/` | Una ronda de pruebas por archivo, con el estado de cada caso. |
| 🐞 `defectos/` | Un archivo por cada defecto encontrado. |
| 📸 `evidencias/` | Capturas organizadas por caso. Los videos se guardan en Drive y se enlazan en los resultados. |

##  06. Cómo repetir las pruebas

1. Abrir Docker Desktop y ejecutar `monitoreo/iniciar.bat`.
2. Ejecutar `monitoreo/verificar.bat` y comprobar que todo salga en OK.
3. Instalar la app con la dirección de la laptop en `config/monitoreo_*_telefono.json`.
4. Seguir los casos de `plan-de-pruebas.md` y revisar el panel indicado en Grafana (http://localhost:3000).

---

<div align="center">

##  07. TECNOLOGÍAS Y HERRAMIENTAS

*Herramientas utilizadas en las pruebas.*

<br>

**MONITOREO**

<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Loki-F9B716?style=for-the-badge&logo=grafana&logoColor=black" />

<br><br>

**AUTENTICACIÓN E INFRAESTRUCTURA**

<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />

<br><br>

**APLICACIÓN BAJO PRUEBA**

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />

<br><br>

**DOCUMENTACIÓN**

<img src="https://img.shields.io/badge/Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white" />
<img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" />

</div>

---

<div align="center">

##  08. REGLAS DE TRABAJO

*Orden y cuidado en cada prueba.*

</div>

| Regla | Aplicación en el proyecto |
|---|---|
| **Nombres claros** | Archivos sin acentos ni espacios, con guiones. |
| **Privacidad** | No subir contraseñas ni datos reales en capturas. |
| **Trazabilidad** | Cada defecto lleva pasos, resultado esperado, obtenido y evidencia. |
| **Evidencia ligera** | Los videos se guardan en Drive y se enlazan. |

###  Gravedad de los defectos

| Gravedad | Cuándo se usa |
|---|---|
| 🔴 **Alta** | Impide usar la app. |
| 🟠 **Media** | Afecta un dato. |
| 🟡 **Baja** | Es un detalle visual. |

##  09. NUESTRA VISIÓN

La calidad es parte de la experiencia. Cada prueba ayuda a que Órbita Kids sea una herramienta segura y confiable para quienes aprenden y para quienes enseñan.

<div align="center">

###  NO SOLO PROBAMOS FUNCIONES, CUIDAMOS EXPERIENCIAS.

*Cada defecto encontrado a tiempo es una mejor experiencia para el usuario.*

</div>

---

<div align="center">

### 🪐 ÓRBITA KIDS

**EXPLORA · APRENDE · DESCUBRE**

*Cada descubrimiento comienza con una pregunta.*

<br>

<img src="../Logos/Orbi_y_Teo_saludando_transparente.webp" width="280" alt="Animación de Órbita Kids"/>

<br>

###  ¡GRACIAS POR EXPLORAR CON NOSOTROS! 

**DESARROLLADO POR ÓRBITA STUDIO**

<sub>QA · MONITOREO · GRAFANA + PROMETHEUS + KEYCLOAK</sub>

<br>

<sub>© 2026 Órbita Studio · Todos los derechos reservados.</sub>

</div>