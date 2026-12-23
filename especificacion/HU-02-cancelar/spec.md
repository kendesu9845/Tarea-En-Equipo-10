# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar mi reserva **para** liberar el laboratorio cuando ya no lo vaya a usar.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado que un estudiante tiene una reserva, cuando la cancela con al menos 1 hora de anticipación al inicio (exactamente 1 hora también es válido), entonces el sistema cancela la reserva, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite del estudiante.
- **CA-07 · Cancelación tardía.** Dado que un estudiante tiene una reserva, cuando intenta cancelarla con menos de 1 hora de anticipación al inicio, entonces el sistema rechaza la cancelación con el mensaje «Solo se puede cancelar con al menos 1 hora de anticipación».
- **CA-08 · Reserva de otra persona.** Dado que existe una reserva de un estudiante, cuando otro estudiante intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «Solo quien hizo la reserva puede cancelarla».
- **CA-09 · Reserva inexistente.** Dado que no existe una reserva con el número indicado, cuando se intenta cancelarla, entonces el sistema rechaza la cancelación con el mensaje «La reserva no existe».

## Fuera de alcance

- Modificar el horario o el laboratorio de una reserva existente.
