# Test Plan — GraphQL Performance Suite
**Version:** 1.0 | **Autor:** Henry Herrera | **Fecha:** 2026-05-30

## Objetivos
Validar el comportamiento y rendimiento de una API GraphQL bajo distintos
escenarios de carga, identificando limites del sistema y cuellos de botella.

## Entorno de pruebas
| Componente | Tecnologia |
|------------|------------|
| API | GraphQL (Apollo Server como referencia) |
| Base de datos | MongoDB (NoSQL) |
| Herramienta | Apache JMeter |
| Protocolo | HTTP/HTTPS + GraphQL over HTTP |

## Tipos de prueba

### 01 - Smoke Test
Verifica que cada endpoint GraphQL responde correctamente.
Valida queries y mutations principales antes de ejecutar carga.
- KPIs: 0 errores, response time < 200ms

### 02 - Load Test
Simula usuarios concurrentes en condiciones normales de uso.
- Patron: rampa gradual hasta carga objetivo, sostenida
- KPIs: P95 < 500ms, error rate < 1%

### 03 - Stress Test
Lleva el sistema mas alla de su capacidad para encontrar el punto de ruptura.
- Patron: incremento progresivo de usuarios hasta fallo
- KPIs: punto donde error rate supera 5%

### 04 - Spike Test
Simula incrementos bruscos de trafico.
- Patron: subida repentina de 0 a carga maxima en segundos
- KPIs: tiempo de recuperacion tras el pico

### 05 - Endurance Test
Carga moderada durante periodo prolongado para detectar memory leaks.
- Patron: usuarios constantes durante tiempo extendido
- KPIs: estabilidad de tiempos, sin degradacion > 10%

### 06 - Scalability Test
Mide como escala el sistema con carga incremental.
- Patron: rampas escalonadas con incrementos fijos
- KPIs: throughput vs usuarios concurrentes

## Metricas monitorizadas
| Metrica | Descripcion |
|---------|-------------|
| Response Time | Tiempo total por request |
| Throughput | Requests por segundo |
| Error Rate | Porcentaje de errores |
| P95/P99 | Percentiles de tiempo de respuesta |
| Active Threads | Usuarios concurrentes activos |

## Criterios de salida
- Smoke: 0 errores en todos los endpoints
- Load: P95 < 500ms, error rate < 1%
- Stress: sistema se recupera tras el pico
- Endurance: sin degradacion > 10% tras ejecucion completa
