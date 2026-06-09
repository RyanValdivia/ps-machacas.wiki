# Plan de Pruebas

## Índice

- [Objetivo General](#objetivo-general)
- [Alcance](#alcance)
- [Estrategia General de Pruebas](#estrategia-general-de-pruebas)
- [Módulos del Sistema](#módulos-del-sistema)
- [Documentos Relacionados](#documentos-relacionados)
- [Ambiente de Pruebas](#ambiente-de-pruebas)
- [Herramientas Utilizadas](#herramientas-utilizadas)
- [Cronograma General](#cronograma-general)
- [Criterios de Entrada](#criterios-de-entrada)
- [Criterios de Salida](#criterios-de-salida)
- [Criterios de Aceptación](#criterios-de-aceptación)

---

# Objetivo General

El presente Plan de Pruebas establece la estrategia general para verificar la calidad del sistema **RegistraMe**. Su propósito es definir los lineamientos, alcance, tipos de pruebas, ambientes, herramientas y criterios que serán utilizados para validar el correcto funcionamiento del software durante su desarrollo.

---

# Alcance

Las actividades de prueba contempladas en este plan abarcan los principales procesos funcionales del sistema, incluyendo la validación de componentes individuales, la integración entre módulos y la verificación de requisitos funcionales.

Las pruebas estarán orientadas a garantizar:

- Correcto funcionamiento de los módulos.
- Integridad de los datos almacenados.
- Comunicación entre componentes.
- Cumplimiento de requisitos funcionales.
- Estabilidad del sistema.

---

# Estrategia General de Pruebas

La estrategia de validación se desarrollará de manera incremental durante los distintos hitos del proyecto.

Las pruebas se ejecutarán en tres niveles:

## Pruebas Unitarias

Validan el comportamiento de componentes individuales de manera aislada.

➡ Ver documento:

- [[Plan de Pruebas Unitarias]]

## Pruebas de Integración

Verifican la interacción entre frontend, backend y base de datos.

➡ Ver documento:

- [[Plan de Pruebas de Integración]]

## Pruebas Funcionales

Validan que el sistema cumpla los requisitos definidos por el cliente y los casos de uso establecidos.

➡ Ver documentos:

- [[Diseño de Pruebas Funcionales]]
- [[Informe de Pruebas Funcionales]]

---

# Módulos del Sistema

Las actividades de prueba cubrirán los siguientes módulos:

## Usuarios y Autenticación

- Inicio de sesión
- Gestión de usuarios
- Control de permisos

## Dashboard

- Visualización de indicadores
- Accesos rápidos

## Punto de Venta

- Registro de ventas
- Emisión de comprobantes

## Inventario

- Gestión de productos
- Control de stock

## Clientes y Recetas

- Registro de clientes
- Gestión de recetas ópticas

## Categorías

- Administración de categorías

## Proveedores

- Gestión de proveedores

## Caja

- Apertura y cierre de caja
- Movimientos financieros

## Configuración de Óptica

- Parámetros generales del sistema
- Personalización del negocio

---

# Documentos Relacionados

| Documento | Descripción |
|------------|------------|
| Plan de Pruebas Unitarias | Estrategia para pruebas unitarias |
| Plan de Pruebas de Integración | Estrategia para pruebas de integración |
| Diseño de Pruebas Funcionales | Casos de prueba definidos |
| Informe de Pruebas Funcionales | Resultados de ejecución |

### Accesos rápidos

- [[Plan de Pruebas Unitarias]]
- [[Plan de Pruebas de Integración]]
- [[Diseño de Pruebas Funcionales]]
- [[Informe de Pruebas Funcionales]]

---

# Ambiente de Pruebas

## Frontend

- React
- TypeScript

## Backend

- Spring Boot
- Java 21

## Base de Datos

- PostgreSQL

## Control de Versiones

- Git
- GitHub

---

# Herramientas Utilizadas

Dependiendo del nivel de prueba podrán utilizarse las siguientes herramientas:

| Herramienta | Propósito |
|------------|------------|
| JUnit | Pruebas unitarias backend |
| Mockito | Simulación de dependencias |
| Vitest | Pruebas unitarias frontend |
| Postman | Validación de APIs |
| Swagger | Documentación y pruebas de endpoints |
| GitHub Issues | Seguimiento de defectos |
| GitHub Projects | Gestión de actividades |

---

# Cronograma General

| Fase | Estado |
|--------|--------|
| Elaboración del plan de pruebas | Completado |
| Diseño de casos de prueba | En desarrollo |
| Pruebas unitarias | Pendiente |
| Pruebas de integración | Pendiente |
| Pruebas funcionales | Pendiente |
| Elaboración de informes | Pendiente |

---

# Criterios de Entrada

Antes de iniciar las pruebas deberá cumplirse lo siguiente:

- Requisitos funcionales aprobados.
- Código fuente disponible.
- Entorno de pruebas configurado.
- Base de datos operativa.
- Casos de prueba definidos.
- Módulos desarrollados y desplegados en ambiente de pruebas.

---

# Criterios de Salida

La fase de pruebas se considerará concluida cuando:

- Todas las pruebas planificadas hayan sido ejecutadas.
- Los defectos críticos hayan sido corregidos.
- Los resultados hayan sido documentados.
- Se hayan generado los informes correspondientes.
- No existan errores bloqueantes pendientes.

---

# Criterios de Aceptación

El sistema será considerado apto para avanzar a etapas posteriores cuando:

- Las funcionalidades críticas operen correctamente.
- No existan defectos de severidad crítica.
- La persistencia de datos sea correcta.
- La comunicación entre módulos funcione adecuadamente.
- Los resultados de las pruebas sean satisfactorios.
- Se alcance una cobertura mínima del 85%.

---

# Navegación

### Documentación de Pruebas

- [[Plan de Pruebas Unitarias]]
- [[Plan de Pruebas de Integración]]
- [[Diseño de Pruebas Funcionales]]
- [[Informe de Pruebas Funcionales]]