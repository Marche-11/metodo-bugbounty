# M04 - Un negativo uniforme necesita control positivo

id: M04
estado: activo
fase: G8
precondicion: cualquiera
costo: 2 min por busqueda
mata-si: (no mata candidatos: evita envios) no puedo exhibir un
         conocido-positivo que ESTA MISMA busqueda, con ESTOS MISMOS flags, si
         encuentra
chequeo: antes de creerle a un negativo: (1) correr la busqueda contra un caso
         que se sabe que existe; (2) imprimir el alcance real de la medicion
         (que directorios, cuantos archivos); (3) verificar el simbolo exacto
         en el arbol, no de memoria
marcador: usos=5 evito=5
origen: cinco instancias en dos dias, todas la misma forma - una medicion
        parcial reportada como respuesta global:
        (a) un grep corrido solo sobre el subdirectorio `vesting` reportado
            como repo-wide, cuando `sale/close_batch.rs` era el codigo de mayor
            riesgo;
        (b) buscar `require_pre_sale` cuando el simbolo era `require_presale`;
        (c) un filtro que excluia las lineas que contenian `* ` mientras se
            cazaban multiplicaciones;
        (d) contar `long` vs `rb_len_t` como proxy de la completitud de la
            migracion, confundiendo largos sin migrar con enteros legitimos;
        (e) `curl` devolviendo `000` en 13 rutas del kubelet, leido como "la
            red bloquea el acceso", cuando era un anidamiento de comillas que
            producia una URL malformada: con la IP pasada literal, las mismas
            rutas devolvieron 401 y 403

## Nota

Las cinco son el mismo error, no cinco errores: **el alcance de la medicion no
era el alcance de la afirmacion**. Ninguna habria sobrevivido 30 segundos si
antes de reportar el negativo se hubiera buscado un positivo conocido.

El caso (d) ademas ensena que **un proxy no es el canal**: contar apariciones
de un identificador no contesta una pregunta de flujo de datos. Esa es la razon
de existir de M10.

El caso (e) ensena que una herramienta puede fallar **antes** de llegar al
objetivo y devolver algo que parece una respuesta del objetivo. Un `000` no es
un "no": es la ausencia de una medicion.
