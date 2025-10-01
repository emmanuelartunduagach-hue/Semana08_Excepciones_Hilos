# Semana08_Excepciones_Hilos

## Sincronizado vs. No sincronizado

Cuando los métodos `depositar` y `retirar` de la clase `CuentaBancaria` están sincronizados (usando `synchronized`), se garantiza que solo un hilo puede modificar el saldo a la vez. Esto evita condiciones de carrera y asegura que el saldo nunca sea negativo ni se produzcan retiros simultáneos incorrectos.

Si se elimina el `synchronized`, varios hilos pueden acceder y modificar el saldo al mismo tiempo, lo que puede provocar que el saldo sea incorrecto (por ejemplo, dos retiros simultáneos que exceden el saldo disponible) y que la excepción de saldo insuficiente no se lance correctamente.

**Ejemplo sincronizado:**
- Solo dos retiros exitosos, el tercero falla por saldo insuficiente.
- El saldo final es correcto.

**Ejemplo no sincronizado:**
- Puede haber más retiros exitosos de los que permite el saldo.
- El saldo final puede ser negativo o incorrecto.

La sincronización es esencial para la integridad de los datos en aplicaciones multihilo.

