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