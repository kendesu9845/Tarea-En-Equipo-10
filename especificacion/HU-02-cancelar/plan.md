# Plan técnico · HU-02

## Decisiones

- Método nuevo en `ServicioReservas`: `public void cancelar(int idReserva, String estudiante, LocalDateTime ahora)`
- Cómo se obtiene la hora actual (ver principio 6 de la constitución): se recibe en el parámetro `ahora`; el método no llama a `LocalDateTime.now()`.
- Qué excepción se lanza en cada criterio de rechazo (CA-07, CA-08, CA-09): `IllegalArgumentException` con el mensaje exacto de la especificación en los tres casos.

## Pruebas

- Archivo de pruebas: `src/test/java/reservas/CancelarTest.java`
