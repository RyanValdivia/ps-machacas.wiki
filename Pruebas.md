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


# Alcance

Las actividades de prueba contempladas en este plan abarcan los principales procesos funcionales del sistema, incluyendo la validación de componentes individuales, la integración entre módulos y la verificación de requisitos funcionales.

Las pruebas estarán orientadas a garantizar:

- Correcto funcionamiento de los módulos.
- Integridad de los datos almacenados.
- Comunicación entre componentes.
- Cumplimiento de requisitos funcionales.
- Estabilidad del sistema.

# Estrategia General de Pruebas

La estrategia de validación se desarrollará de manera incremental durante los distintos hitos del proyecto.

Las pruebas se ejecutarán en tres niveles:

## Pruebas Unitarias

Validan el comportamiento de componentes individuales de manera aislada.

Ver documento: [[Plan de Pruebas Unitarias]]

## Pruebas de Integración

Verifican la interacción entre frontend, backend y base de datos.

Ver documento: [[Plan de Pruebas de Integración]]

## Pruebas Funcionales

Validan que el sistema cumpla los requisitos definidos por el cliente y los casos de uso establecidos.

Ver documentos:

- [[Diseño de Pruebas Funcionales]]
- [[Informe de Pruebas Funcionales]]

# Módulos del Sistema

Las actividades de prueba cubrirán los principales módulos funcionales del sistema RegistraMe.

| Módulo | Funcionalidades Principales |
|---------|---------|
| Usuarios y Autenticación | Inicio de sesión, gestión de usuarios y control de permisos |
| Dashboard | Visualización de indicadores y accesos rápidos |
| Punto de Venta | Registro de ventas y emisión de comprobantes |
| Inventario | Gestión de productos y control de stock |
| Clientes y Recetas | Registro de clientes y administración de recetas ópticas |
| Categorías | Administración de categorías de productos |
| Proveedores | Gestión y mantenimiento de proveedores |
| Caja | Apertura, cierre y control de movimientos financieros |
| Configuración de Óptica | Parámetros generales y personalización del negocio |


# Ambiente de Pruebas

## Frontend

- React
- TypeScript

## Backend

- Spring Boot
- Java 21

## Base de Datos

- PostgreSQL

# Criterios de Entrada

Antes de iniciar las pruebas deberá cumplirse lo siguiente:

- Requisitos funcionales aprobados.
- Código fuente disponible.
- Entorno de pruebas configurado.
- Base de datos operativa.
- Casos de prueba definidos.
- Módulos desarrollados y desplegados en ambiente de pruebas.


# Criterios de Salida

La fase de pruebas se considerará concluida cuando:

- Todas las pruebas planificadas hayan sido ejecutadas.
- Los defectos críticos hayan sido corregidos.
- Los resultados hayan sido documentados.
- Se hayan generado los informes correspondientes.
- No existan errores bloqueantes pendientes.

# Criterios de Aceptación

El sistema será considerado apto para avanzar a etapas posteriores cuando:

- Las funcionalidades críticas operen correctamente.
- No existan defectos de severidad crítica.
- La persistencia de datos sea correcta.
- La comunicación entre módulos funcione adecuadamente.
- Los resultados de las pruebas sean satisfactorios.
- Se alcance una cobertura mínima del 85%.
