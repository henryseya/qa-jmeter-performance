# qa-jmeter-performance

![JMeter](https://img.shields.io/badge/Apache%20JMeter-D22128?style=flat&logo=apachejmeter&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

## Descripcion
Suite completa de Performance Testing para APIs GraphQL usando Apache JMeter.
Incluye 6 tipos de prueba en un unico script organizado por Thread Groups,
disenado sobre un entorno propio con servidor GraphQL y base de datos MongoDB.

## Stack Tecnologico
| Herramienta | Proposito |
|-------------|-----------|
| Apache JMeter 5.x | Motor de performance testing |
| GraphQL | Protocolo de API bajo prueba |
| MongoDB | Base de datos NoSQL del entorno |
| Apollo Server | Arquitectura GraphQL de referencia |

## Tipos de Prueba
| Thread Group | Tipo | Objetivo |
|-------------|------|----------|
| 01 | Smoke Test | Validar funcionalidad antes de carga |
| 02 | Load Test | Carga sostenida con usuarios esperados |
| 03 | Stress Test | Encontrar punto de ruptura del sistema |
| 04 | Spike Test | Picos bruscos de trafico inesperado |
| 05 | Endurance Test | Estabilidad en ejecucion prolongada |
| 06 | Scalability Test | Comportamiento bajo carga escalonada |

## Estructura
qa-jmeter-performance/
├── tests/
│   └── graphql_performance_suite.jmx
├── docs/
│   └── test-plan.md
├── reports/
└── README.md
## Como ejecutar

### GUI
```bash
jmeter -t tests/graphql_performance_suite.jmx
```

### Linea de comandos
```bash
jmeter -n -t tests/graphql_performance_suite.jmx -l reports/results.jtl -e -o reports/html/
```

### Configuracion previa
Antes de ejecutar configura en el script:
- BASE_URL: URL de tu servidor GraphQL
- THREADS: Numero de usuarios concurrentes
- RAMP_UP: Tiempo de rampa en segundos

## Nota de seguridad
Las URLs, tokens y datos de entorno han sido eliminados del script.
El repositorio contiene unicamente la estructura y logica de las pruebas.

## Documentacion
Ver [docs/test-plan.md](docs/test-plan.md) para el plan de prueba completo.
