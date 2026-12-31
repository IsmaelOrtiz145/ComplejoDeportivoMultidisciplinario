# Requerimientos funcionales

## Autenticación

- Iniciar sesión
- Cerrar sesión
- Verificar correo

## Gestionar Reservas

- Registrar reserva
- Consultar reserva
- Modificar reserva
- Consultar disponibilidad
- Cancelar reserva
- Cancelar reservas suspendidas vencidas (automático)
- Suspender reserva
- Suspender reservas de sectores o instalaciones cerrados (automático)
- Registrar ausencia
  - Aplicar tolerancia o sanción por ausencia (automático)
- Registrar check-in
- Reasignar reserva suspendida
- Registrar fin de turno
  - Validar socios participantes
  - Calcular precio final con descuento (automático)

## Gestionar Membresías

- Consultar membresía
- Solicitar cambio de membresía
- Cancelar membresía
- Registrar falta de pago
- Asignar plan gratuito (automático)
- Renovar membresía (automático)
- Registrar falta de pago (automático)

## Gestionar Estacionamientos 

- Registrar estacionamiento
- Modificar estacionamiento
- Consultar estacionamiento
- Inhabilitar estacionamiento
- Habilitar estacionamiento

## Gestionar Registros de Estacionamientos

- Registrar ingreso de vehiculo
- Registrar egreso de vehiculo
  - Calcular tiempo de permanencia (automático)
  - Aplicar beneficio de estacionamiento (automático)
  - Calcular costo de registro (automático)
- Consultar registro de estacionamiento

## Gestionar Equipamientos

- Registrar equipamiento
- Modificar equipamiento
- Consultar equipamiento
- Inhabilitar equipamiento
- Habilitar equipamiento

## Gestionar Ítems de Equipamiento

- Registrar ítem
- Modificar ítem
- Consultar ítem
- Inhabilitar ítem
- Habilitar ítem

## Gestionar Registro de Equipamiento

- Registrar préstamo de equipamiento
- Registrar devolución de equipamiento
- Registrar devolución con daños
    - Aplicar recargo por daños (automático)
- Registrar equipamiento no devuelto
  - Aplicar cargo por reposición (automático)
- Consultar registro de equipamiento

## Gestionar Usuarios

- Registrar usuario
- Modificar usuario
- Consultar usuario
- Asignar rol a usuario
- Suspender usuario
  - Cancelar sus reservas futuras (automático)
  - Reactivar al vencer la suspensión (automático)
- Inhabilitar usuario
  - Cancelar sus reservas futuras (automático)
- Habilitar usuario

## Gestionar Sectores

- Registrar sector
- Modificar sector
- Consultar sector
- Inhabilitar sector
  - Inhabilitar sus instalaciones (automático)
  - Suspender las reservas afectadas (automático)
- Habilitar sector

## Gestionar instalaciones

- Registrar instalacion
- Modificar instalacion
- Consultar instalacion
- Inhabilitar instalacion
  - Suspender las reservas afectadas (automático)
- Habilitar instalación

## Gestionar Pagos

- Registrar pago
  - Emitir comprobante (automático)
- Consultar pago
- Anular pago
- Registrar reintegro
- Consultar deudas
- Pagar deudas

## Gestionar Medios de Pago

- Registrar medio de pago
- Modificar medio de pago
- Consultar medio de pago
- Inhabilitar medio de pago
- Habilitar medio de pago

## Gestionar Beneficios

- Registrar beneficio
- Modificar beneficio
- Consultar beneficio
- Inhabilitar beneficio
- Habilitar beneficio
- Asignar beneficio a un plan
- Quitar beneficio de un plan

## Gestionar Planes

- Registrar plan
- Consultar plan
- Modificar plan
- Inhabilitar plan
- Habilitar plan
- Asignar medio de pago a un plan
- Quitar medio de pago de un plan