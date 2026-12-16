# Project-Dodo

Sistema de detección de tráfico de red anómalo o malicioso, con inteligencia artificial y machine learning, pensado para PyMEs e instituciones educativas

## Descripción del proyecto

Analiza el tráfico de una red, aprende cómo es su comportamiento normal y avisa cuando detecta algo fuera de lo común, como ataques DDoS, escaneos de puertos o intentos de fuerza bruta. Muestra las alertas en un panel web con texto en vivo mediante bots, y puede bloquear la IP sospechosa de forma automática o con confirmación del usuario. Este proyecto se desarolla en una red simulada para la materia de Tecnologías Emergentes para el Desarrollo de Soluciones (UABC, FCQI)

## Problemática

Las PYMEs y escuelas dependen de su red para operar, y a pesar de esto casi nunca tienen un equipo destinado a vigilarla todo el día. Las herramientas hoy en día son caras y difíciles de configurar, o solo detectan ataques ya conocidos, por lo que ataques nuevos pueden pasar por desapercibido y hacer daño. 

## Objetivo

**General** : desarrollar un sistema que detecte tráfico anómalo en una red simulada y avise al al administrador de forma clara y a tiempo.

**Específicos**
- Capturar y analizar el tráfico de red.
- Entrenar un modelo de machine learning que distinga tráfico normal de anómalo.
- Mostrar alertas por nivel de gravedad en un panel web.
- Permitir bloquear IPs de forma manual o automática, con lista de IPs de confianza.

##Funcionalidades principales

| Funcionalidad | Prioridad |
|---|---|
| Alertas en tiempo real por gravedad | [Alta] |
| Captura y análisis de la red | [Alta] |
| Mapa de topología de la red | [Media] |
| Panel de configuración (sensibilidad, bloqueo, IPs de confianza) | [Media] |
| Historial y registros | [Baja] |
| Métricas | [Baja] |

## Stack tencológico

| Capa | Tecnología |
|---|---|
| Interfaz de usuario | Aplicación de escritorio (Windows) con Electron y React |
| API y comunicación | FastAPI (API REST) y WebSocket para datos en tiempo real, con autenticación |
| Lógica de negocio | Python, controlador SDN con Ryu / OS-Ken ***aun por definir*** (recolector de estadísticas, motor de detección por umbrales, mitigación con FlowMod, gestor de topología y de alertas) |
| Inteligencia artificial | Random Forest con scikit-learn (clasifica tráfico normal / ataque) |
| Base de datos de eventos y logs | PostgreSQL / SQLite ***aun por definir*** |
| Base de datos de métricas | InfluxDB (series de tiempo) |
| Red de pruebas | Mininet con switches OpenFlow (Open vSwitch), hosts h1–h9 y un servidor web |
| Análisis de capturas | Wireshark (archivos .pcap) |
| Control de versiones | Git y GitHub |

## Arquitectura del sistema

Flujo general: **Red simulada → Captura de tráfico → Procesamiento → Modelo de ML → Bots → Panel web**

- **Captura:** obtiene los metadatos del tráfico (origen, destino, puerto, protocolo, tamaño y frecuencia).
- **Modelo de ML:** clasifica el tráfico como normal o anómalo.
- **Bots:** Monitor (vigila), Analista (explica por qué se marcó) y Guardián (bloquea).
- **Panel web:** muestra alertas, mapa, tráfico y configuración.


## Integrantes

| Nombre | Usuario de GitHub |
|---|---|
| Lopez Acosta Jesus Martin | @ReizCookie] |
| Cota Diaz De Leon Carlo | @carlocdl] |
| Zazueta Bojorquez Angel Everardo | @AngelZ-19] |

## Prototipo de alta fidelidad

https://www.figma.com/design/HYlk3pIVYSmfA9ORpgBn19/Untitled?node-id=3-2&t=tTC6aMR29fDmFHKQ-1 

## Estructura del repositorio

Project Dodo/
├── README.md
├── .gitignore
├── docs/
│   ├── requisitos/          funcionalidades, prioridades
│   ├── diseno/              
│   ├── arquitectura/        
│   └── reportes/            reportes de cada actividad
├── src/
│   ├── frontend/            
│   ├── backend/             
│   ├── controlador/         
│   ├── ml/                  
│   └── red/                 
├── recursos/
│   ├── datasets/            datos para entrenar el modelo
│   ├── capturas/            archivos .pcap de Wireshark
│   └── imagenes/            logo, mascota, capturas de pantalla
└── tests/
    ├── backend/
    ├── ml/
    └── red/                 pruebas de ataques simulados (DDoS, escaneo, fuerza bruta)









