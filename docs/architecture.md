# Arquitectura de referencia

## Topología
Una isla hexagonal puede participar en un clúster, una línea o trabajar de forma independiente. La forma hexagonal es una hipótesis de diseño físico; será comparada con alternativas durante el prototipado.

## Planos de integración
1. Mecánico: geometría, requisitos de carga, rigidez y precisión.
2. Eléctrico: compatibilidad y protecciones apropiadas, separadas por proceso.
3. Datos: adaptadores con interfaces documentadas y estados.
4. Coordenadas: referencia y calibración verificadas cuando exista transferencia.
5. Seguridad: protecciones independientes, autorización y operación acotada.
6. Logística: puntos de entrega, inventario, ocupación y evidencia de transferencia.

## Contrato de capacidad propuesto
```yaml
id: optic.compact.v0
kind: observation
base_compatibility: pending_validation
mode: simulation
capabilities:
  - capture_image
  - report_status
approval: operator
```

No es una especificación de control industrial ni una declaración de certificación.

## Scheduler
Separar planificación de ejecución. El planificador propone asignaciones; un validador revisa el manifiesto del kit, las precondiciones, el estado, la compatibilidad, la disponibilidad y la autorización. El adaptador ejecuta únicamente operaciones admitidas. Los controles independientes conservan la autoridad física.

Estados: IDLE, PREFLIGHT, AWAITING_APPROVAL, READY, RUNNING, COMPLETED, BLOCKED, FAULT, STOPPED.

## Simulación
Crear un mapa de islas con capacidades, tiempos simulados y dependencias. Comparar trabajos paralelos y secuenciales. Etiquetar claramente toda telemetría simulada. Medir los tiempos reales más adelante.

## Arquitectura de software
Aplicación local, persistencia local, contratos versionados, adaptadores reemplazables, pruebas unitarias e integración, auditoría, telemetría e informes. Los servicios pueden ejecutarse en contenedores donde resulte apropiado; el acceso directo a hardware debe aislarse.

## Siguiente ADR
Decidir clases de base, geometría de acoplamiento, alcance del primer kit comercial y protocolo de interoperabilidad.
