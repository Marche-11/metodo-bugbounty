# M10 - Un negativo que importa se produce con CodeQL, no con grep

id: M10
estado: en-prueba
fase: EC1
precondicion: tipo=repo
costo: ~8 core-h de Codespace (de 180/mes)
mata-si: (no mata candidatos: evita envios y cierra lineas) la consulta no
         encuentra hermanas **y** si encuentra el caso pre-parche (control
         positivo) -> el negativo es creible y la linea se cierra con evidencia
chequeo: 1) extraer la firma del parche en una frase: que valor, por que
         camino, hacia que uso. 2) escribirla en
         `computo/codeql/consultas/<nombre>.ql`. 3) **correr primero sobre el
         commit ANTERIOR al parche.** 4) solo si el positivo dio positivo,
         correr sobre el arbol actual
marcador: usos=0 **en-prueba**
origen: no viene de un fracaso propio sino de la forma del fracaso dominante:
        el negativo parcial de M04, cinco veces en dos dias, cuatro de ellas
        por grep. CodeQL hace flujo de datos de verdad, asi que "no hay
        hermanas" pasa de ser una sensacion a ser una afirmacion sostenible

## Nota: el control positivo es el paso 3, no el ultimo

Esta es la regla que no se saltea. Si la consulta no encuentra el bug que el
parche ya arreglo, **la consulta esta mal; no es que el codigo este limpio**.
Hasta que el positivo no da positivo, el negativo no vale nada.

## El ejemplo que mejor lo demuestra (firma de truncamiento de Ruby)

La firma `rb_len_t x = FIX2LONG(fixnum)`: el valor del Fixnum puede ocupar 62
bits, pero sale por `rb_fix2long`, cuyo tipo de retorno es `long` -32 bits en
Win64- asi que se trunca antes de llegar al destino de 64 bits. La firma no es
el identificador (`FIX2LONG` aparece cientos de veces y casi todas son
correctas), es la **combinacion de tipos**.

Y la consulta del diseno, **tal como esta escrita, encuentra cero en Linux**:
`getSize()` depende de la plataforma donde se construyo la base de datos, y en
el Codespace es Linux64, donde `long` si mide 8 bytes. Ademas `FIX2LONG` es una
**macro**: si la base no expandio la llamada a `rb_fix2long`, hay que atacarla
por `MacroInvocation` y no por `FunctionCall`.

O sea: una consulta correcta en apariencia que devuelve un negativo perfecto y
falso. Es exactamente el falso negativo que M04 existe para atrapar, y es la
razon por la que el control positivo va tercero y no ultimo. La version
utilizable modela el tamano por nombre de tipo, no por `getSize()`.
