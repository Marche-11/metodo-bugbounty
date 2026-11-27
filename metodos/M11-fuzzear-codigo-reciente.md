# M11 - Fuzzear solo codigo recien agregado o poco transitado

id: M11
estado: en-prueba
fase: EC2
precondicion: lenguaje=rust,c
costo: 24 core-h (4 nucleos x 6 h). Techo: 2 campanas/mes
mata-si: el objetivo ya esta en OSS-Fuzz y la ruta elegida es transitada - la
         campana va a reproducir crashes conocidos y un duplicado cuesta
         accuracy igual que un falso positivo
chequeo: antes de encender la maquina: (1) confirmar si el objetivo esta en
         OSS-Fuzz y que arneses trae el arbol (`fuzz/`, `*_fuzzer.c`); (2)
         elegir una ruta recien agregada o poco transitada; (3) FZ5 obligatorio
         al terminar: buscar el crash en issues, en el rastreador de OSS-Fuzz y
         en los CVE recientes ANTES de celebrar
marcador: usos=0 **en-prueba**
origen: un crash es el unico hallazgo que no se puede cerrar como "teorico"
        (M07: dos reportes de Pinterest cerrados asi con PoC real), y ahora hay
        maquina donde correrlo. El metodo nace con su limitacion ya conocida,
        no la aprendio a golpes

## Nota: la limitacion es el punto del metodo

`ruby/ruby` esta en **OSS-Fuzz**, corriendo todo el dia con mucho mas computo
que 180 core-hours al mes. Fuzzear su parser principal produce duplicados. El
rendimiento esta donde el fuzzer continuo todavia no llego: **codigo recien
agregado** -para Ruby, el sprint de seguridad de memoria del 17-20 nov 2026- y
**rutas poco transitadas**, `ext/` entre ellas.

En Rust/Anchor el techo es mas bajo y conviene decirlo antes de gastar: no hay
corrupcion de memoria, hay `panic!` y overflow. Su severidad depende de una
pregunta que es de G10/M06: ese panico deja fondos bloqueados o una cuenta
irrecuperable, o solo aborta la instruccion que el propio atacante invoco? Si
es lo segundo, no cruza nada y la campana no produjo un reporte.

## La trampa de las core-hours

Un fuzzer mantiene la CPU al 100%, asi que `--idle-timeout` **nunca se
dispara** y la maquina factura hasta que se borre. `-max_total_time` es
obligatorio, no opcional, y la maquina se borra a mano igual.
