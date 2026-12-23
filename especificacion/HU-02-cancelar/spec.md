# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar mi reserva **para** liberar el laboratorio cuando ya no lo vaya a usar.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado que un estudiante tiene una reserva, cuando la cancela con la anticipación mínima requerida, entonces el sistema cancela la reserva.
  [NECESITA ACLARACIÓN: ¿con cuánta anticipación mínima se puede cancelar una reserva?]
  [NECESITA ACLARACIÓN: después de cancelar, ¿qué pasa con el laboratorio y con el límite de reservas del estudiante?]
- **CA-07 · Cancelación tardía.** Dado que un estudiante tiene una reserva, cuando intenta cancelarla sin la anticipación mínima, entonces el sistema rechaza la cancelación con el mensaje «[COMPLETAR]».
- **CA-08 · Reserva de otra persona.** Dado que existe una reserva de un estudiante, cuando otro estudiante intenta cancelarla, entonces el sistema rechaza la cancelación.
  [NECESITA ACLARACIÓN: ¿puede un estudiante cancelar la reserva de otro? ¿Qué mensaje se muestra?]
- **CA-09 · Reserva inexistente.** Dado que no existe una reserva con el número indicado, cuando se intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «[COMPLETAR]».

## Fuera de alcance

- Modificar el horario o el laboratorio de una reserva existente.
