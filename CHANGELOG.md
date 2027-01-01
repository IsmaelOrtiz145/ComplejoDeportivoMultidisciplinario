# Changelog

## 31-12-2026

### Requerimientos (`docs/01-requerimientos.md`)

#### Agregado

- Módulos de Autenticación, Beneficios, Membresías, Medios de Pago e Ítems de Equipamiento.
- **Usuarios:** asignar rol, suspender, inhabilitar y habilitar.
- **Sectores, instalaciones y estacionamientos:** habilitar.
- **Reservas:** consultar disponibilidad, reasignar reserva suspendida, registrar check-in, registrar fin de turno y validar socios participantes.
- **Planes:** habilitar, y asignar o quitar medios de pago.
- **Pagos:** registrar reintegro, consultar deudas y pagar deuda.
- **Equipamiento:** habilitar y registrar equipamiento no devuelto.
- Tareas automáticas asociadas, como sanciones, descuentos, suspensiones de reservas, renovación de membresías y emisión de comprobantes.

#### Cambiado

- "Desactivar plan" pasa a "Inhabilitar plan".
- "Dar de baja" pasa a "Inhabilitar" en usuarios y equipamiento.
- Los cálculos del estacionamiento pasan a ser tareas automáticas del egreso.

#### Eliminado
- Dar de baja reserva (se usa cancelar o suspender).
- Modificar pago (un error se corrige anulando y registrando de nuevo).
- Modificar plan de usuario (reemplazado por el módulo de Membresías).

# Changelog

## [Sin publicar]

### Requerimientos (`docs/01-requerimientos.md`)

#### Agregado
- Módulos de Autenticación, Beneficios, Membresías, Medios de Pago e Ítems de Equipamiento.
- **Usuarios:** asignar rol, suspender, inhabilitar y habilitar.
- **Sectores, instalaciones y estacionamientos:** habilitar.
- **Reservas:** consultar disponibilidad, reasignar reserva suspendida, registrar check-in, registrar fin de turno y validar socios participantes.
- **Planes:** habilitar, y asignar o quitar medios de pago.
- **Pagos:** registrar reintegro, consultar deudas y pagar deuda.
- **Equipamiento:** habilitar y registrar equipamiento no devuelto.
- Tareas automáticas asociadas, como sanciones, descuentos, suspensiones de reservas, renovación de membresías y emisión de comprobantes.

#### Cambiado
- "Desactivar plan" pasa a "Inhabilitar plan".
- "Dar de baja" pasa a "Inhabilitar" en usuarios y equipamiento.
- La devolución con daños pasa a ser parte de la devolución de equipamiento.
- Los cálculos del estacionamiento pasan a ser tareas automáticas del egreso.

#### Eliminado
- Dar de baja reserva (se usa cancelar o suspender).
- Modificar pago (un error se corrige anulando y registrando de nuevo).
- Modificar plan de usuario (reemplazado por el módulo de Membresías).

### Reglas de negocio (`docs/02-reglas-de-negocio.md`)

#### Agregado
- Definiciones de socio de pago y reserva activa.
- Reglas de horario, disponibilidad, superposiciones, modificación, deudas y turnos impagos.

#### Cambiado
- Las reservas se pagan al terminar el turno y las sanciones se registran como deuda.
- El descuento por socios pasa a ser proporcional a los socios presentes.
- Un turno interrumpido desde la mitad se paga al 50%.
- El cierre de un sector o instalación suspende las reservas en lugar de cancelarlas.
- El cambio de plan se aplica al terminar el período actual.
- Las reglas se reordenaron por tema y se renumeraron.