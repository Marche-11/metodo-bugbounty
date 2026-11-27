# M02 - Empezar por el parche, no por el repo

id: M02
estado: activo
fase: G6
precondicion: tipo=repo
costo: 1 llamada delegada (T2), ~5 min de espera
mata-si: no hay arreglos de seguridad recientes de los que extraer una firma,
         o ninguno admite alineacion con una funcion hermana sin tocar
chequeo: correr delegacion/T2-patch-first.md sobre el repo; listar los commits
         de seguridad de los ultimos 6 meses, leer el DIFF de cada uno (no el
         mensaje) y extraer la firma: que valor, por que camino, hacia que uso
marcador: usos=3 mato=1 fallo=0
origen: auditar en frio codigo maduro dio 0 hallazgos en 9 intentos. Todas las
        pistas reales salieron de extraer la firma de un parche de seguridad
        reciente y barrer las hermanas sin tocar. 2026-11-26 mato a
        kubernetes/git-sync: su unico commit cercano a seguridad en 100,
        `759bfe92c2` (2026-07-16, "change logic around symlink"), al leer el
        diff resulto ser un refactor de ordenamiento de hooks (introduce
        `syncHooks`, mueve las llamadas de `main()` a `SyncRepo`), no un
        arreglo. Sin firma de bug que barrer

## Nota

El mensaje del commit no es la firma. `759bfe92c2` dice "symlink" y no arregla
nada de symlinks: hay que leer el diff. Un metodo que se conforma con el
mensaje produce pistas falsas, y eso es peor que no tener pista.

## LIMITACION: un "no hay parche" no es un "esta seguro"

G6 **asume un objetivo con rotacion de commits de seguridad**. Un objetivo de
baja actividad no tiene parches porque nadie lo esta tocando, **no porque este
endurecido**. Las dos cosas se ven iguales en `git log` y son opuestas.

Regla: si G6 mata por ausencia de parches **y** G3/G5 dieron senal positiva
(mantenido, sin endurecimiento activo, sin modelo de seguridad documentado), el
candidato **no se descarta**: pasa a G7 y queda en cola para la etapa de
computo (EC1/EC2). Descartarlo seria confundir "no tengo punto de entrada
barato" con "no hay nada aqui".

Caso: `kubernetes/git-sync`, 2026-11-26. Ver
`decision/candidatos/2026-11-26-git-sync.md`.
