Casos de Prueba para la Clase Integer
1. Test ParseIntValidNumber

Descripción: Este caso de prueba verifica que Integer.parseInt convierte correctamente una cadena de texto a un entero.
Pasos:
Llamar a Integer.parseInt con la cadena "123".
Comparar el resultado con el entero 123.
Datos de entrada: "123"
Resultado esperado: El resultado debe ser igual a 123.

2. Test ParseIntInvalidNumber

Descripción: Este caso de prueba verifica que Integer.parseInt lanza una NumberFormatException al intentar convertir una cadena no numérica.
Pasos:
Llamar a Integer.parseInt con la cadena "abc".
Esperar una NumberFormatException.
Datos de entrada: "abc"
Resultado esperado: Se debe lanzar una NumberFormatException.

3. Test ValueOfValidNumber

Descripción: Este caso de prueba verifica que Integer.valueOf convierte correctamente una cadena a un objeto Integer.
Pasos:
Llamar a Integer.valueOf con la cadena "123".
Verificar que el resultado no sea null.
Verificar que el valor del objeto Integer sea 123.
Datos de entrada: "123"
Resultado esperado: El objeto Integer no es null y tiene un valor de 123.