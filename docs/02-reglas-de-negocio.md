# 📜 Reglas de Negocio

## Definiciones
 
- **Socio de pago:** usuario HABILITADO con una membresía ACTIVO de un plan distinto del gratuito. Con FALTA_DE_PAGO no se considera socio de pago.
- **Reserva activa:** reserva en estado CONFIRMADA, EN_ESPERA o EN_CURSO.

## 1. Hacer una reserva
 
### RN-001 – Sesión y propietario
Para reservar hay que iniciar sesión y ademas la reserva queda a nombre de quien la confirma.
 
### RN-002 – Disponibilidad
Solo reservan usuarios HABILITADOS, en instalaciones reservables y HABILITADAS.
 
### RN-003 – Máximo de reservas activas
Un cliente puede tener como máximo 3 reservas activas. Las SUSPENDIDAS no cuentan.
 
### RN-004 – Anticipación
Los socios de pago pueden reservar con hasta 30 días de anticipación. El resto, con hasta 14 días.
 
### RN-005 – Duración del turno
Las instalaciones reservables se alquilan por turnos de exactamente 1 o 2 horas.
 
### RN-006 – Horario
El complejo atiende de 8:00 a 23:00. Las reservas comienzan en horas en punto, no antes de la apertura, y no pueden terminar después del cierre.
 
### RN-007 – Sin superposiciones
Una instalación no puede tener dos reservas que se crucen. Las reservas canceladas, suspendidas o con ausencia registrada no ocupan el horario.
 
## 2. Modificar, cancelar, suspender y faltar
 
### RN-008 – Modificación
Una reserva solo se puede modificar con 24 horas o más de anticipación.
 
### RN-009 – Cancelación
La cancelación la realiza el cliente. Con 24 horas o más de anticipación no tiene costo. Con menos, genera una sanción del 50% del precio inicial.
 
### RN-010 – Ausencia
Pasados 15 minutos del inicio sin check-in, el operador puede registrar la ausencia, liberando la instalación, y se genera una sanción del 100% del precio inicial.
 
### RN-011 – Tolerancias de socios anuales
Los socios anuales tienen 2 tolerancias por año de membresía, que se comparten entre cancelaciones tardías y ausencias. Cada una consume una tolerancia y no genera sanción.
 
### RN-012 – Cobro de sanciones
Las tolerancias disponibles se usan primero.
- Socio mensual: la sanción se suma a su próximo pago del plan. Si vence el plazo de ese pago (RN-025) sin abonarla, no puede crear reservas hasta pagarla.
- Socio anual sin tolerancias y usuario del plan gratuito: no pueden crear reservas hasta pagarla.
 
### RN-013 – Suspensión por causas ajenas
Ante lluvia en instalaciones no aptas, roturas o cierres, la reserva pasa a SUSPENDIDA. La suspensión la realiza el personal, indicando el motivo.
 
### RN-014 – Resolución de reservas suspendidas
El cliente tiene 30 días para reasignarla o cancelarla sin costo. Al iniciar sesión se le avisa.
- Para reasignar debe tener menos de 3 reservas activas.
- Al reasignar no se aplica el límite de 14 días.
- Vencido el plazo, se cancela automáticamente sin costo.
 
### RN-015 – Interrupción de un turno en curso
- Antes de la mitad: el cliente reasigna o cancela, sin pagar el turno.
- Desde la mitad: paga el 50% del turno y la reserva se da por COMPLETADA.
 
## 3. Pagos y precios
 
### RN-016 – Momento del pago
La reserva se paga al terminar el turno. Paga una sola persona.
 
### RN-017 – Turno impago
Un cliente con un turno terminado sin pagar no puede crear reservas hasta pagarlo. Las tolerancias no lo cubren.
 
### RN-018 – Precio de la reserva
El precio inicial se fija al crear la reserva y no cambia por aumentos posteriores.
- Al modificar: si cambia la instalación o la duración, se recalcula con la tarifa actual. Si solo cambia la fecha u hora, se conserva.
- Al reasignar: si mantiene las condiciones, se conserva. Si pide más horas o una instalación más cara, se recalcula. Si el nuevo turno cuesta menos, se toma el valor menor.
 
### RN-019 – Validación de socios
Al finalizar el turno, el operador carga la cantidad de participantes y el DNI de los socios de pago presentes, sin repetidos. Los participantes no pueden superar la capacidad de la instalación y los socios no pueden superar a los participantes.
 
### RN-020 – Descuento por socios
descuento = 50% × (socios de pago presentes / participantes)
 
Se aplica sobre el precio inicial. Si además el turno se interrumpió desde la mitad (RN-015), el 50% se aplica sobre el precio ya descontado.
 
## 4. Membresías
 
### RN-021 – Plan gratuito
Se asigna al registrarse y cuando un plan pago se cancela, se anula o no se renueva. No tiene costo ni fecha de fin.
 
### RN-022 – Membresía única y cambio de plan
Un usuario tiene una sola membresía vigente. Un cambio se aplica al terminar el período actual y puede cancelarse antes. El nuevo plan se paga cuando empieza, así que cancelar el cambio antes no genera reintegro. Desde el plan gratuito se aplica al confirmarse el pago.
 
### RN-023 – Requisito para contratar o cambiar
Solo los usuarios HABILITADOS pueden contratar o cambiar un plan.
 
### RN-024 – Renovación y costo
La renovación es automática. El costo se fija al crear cada membresía y cada renovación toma el precio vigente del plan, visible en el perfil antes de renovar.
 
### RN-025 – Pago y caducidad
- Al contratar desde el plan gratuito, la primera cuota se paga en el momento.
- Al cambiar entre planes de pago, la primera cuota del plan nuevo se paga cuando este empieza, con el mismo plazo de gracia que una renovación.
- En cada renovación hay un plazo de gracia desde el inicio del período: 5 días (mensual) o 30 días (anual).
- Mientras la cuota esté pendiente, la membresía queda en FALTA_DE_PAGO y no da beneficios.
- Vencido el plazo, se cancela y vuelve el plan gratuito.
 
### RN-026 – Anulación y reintegro
Se puede anular un plan nuevo o renovado dentro de los 10 días (mensual) o 30 días (anual) desde el pago. El primer reintegro del usuario es del 100% del valor del plan y los siguientes, del 40%. No incluye sanciones pagadas.
 
### RN-027 – Plan no disponible
Las membresías vigentes de un plan en estado NO_DISPONIBLE se mantienen hasta su fecha de fin y no se renuevan. No se pueden contratar membresías nuevas de ese plan. Al terminar, el usuario vuelve al plan gratuito.
 
## 5. Estacionamiento, accesos y equipamiento
 
### RN-028 – Ingreso al estacionamiento
Con el aforo completo no ingresa nadie hasta que salga un vehículo. Pueden ingresar usuarios registrados e invitados. Un vehículo sin patente debe asociarse a un usuario.
 
### RN-029 – Estacionamiento gratuito
Un socio de pago con una reserva estaciona gratis desde 30 minutos antes del inicio hasta 30 minutos después del fin. El tiempo fuera de esa ventana se cobra. Sin reserva, se cobra la estadía.
 
### RN-030 – Gimnasio y piletas techadas
No se reservan y solo pueden ingresar los socios de pago.
 
### RN-031 – Préstamo de equipamiento
El equipamiento prestable está incluido sin cargo en el alquiler.
 
### RN-032 – Daños y faltantes
Por un ítem con daño severo o no devuelto se cobra el 100% de su valor de reposición. El desgaste normal no se cobra. El cargo se suma al pago del turno, a nombre de quien reservó, sin descuentos ni tolerancias. Si no se paga, se bloquean nuevas reservas.
 
## 6. Inhabilitaciones y sanciones a usuarios
 
### RN-033 – Usuario suspendido o inhabilitado
Sus reservas futuras se cancelan automáticamente, sin sanción.
 
### RN-034 – Pago de deudas
Un usuario SUSPENDIDO o INHABILITADO puede pagar sus deudas. Pagar no le habilita reservas ni planes, ni levanta la sanción.
 
### RN-035 – Inhabilitación de sector
Inhabilitar un sector inhabilita sus instalaciones. Al reabrirlo, cada una se habilita manualmente, y ninguna puede habilitarse si el sector sigue inhabilitado.
 
### RN-036 – Reservas afectadas por un cierre
Al inhabilitar un sector o instalación se puede indicar una fecha estimada de reapertura.
- Con fecha: las reservas CONFIRMADAS hasta esa fecha pasan a SUSPENDIDA.
- Sin fecha: se suspenden todas las futuras.