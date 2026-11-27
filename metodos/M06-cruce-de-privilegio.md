# M06 - Un bug de validacion no es una vulnerabilidad sin cruce de privilegio

id: M06
estado: activo
fase: G10
precondicion: cualquiera
costo: 10 min
mata-si: existe una ruta YA PERMITIDA que logra el mismo efecto, **o el codigo
         ya contiene la guarda que la documentacion nunca menciona**
chequeo: (1) nombrar al atacante, que tiene antes y que tiene despues; (2)
         buscar una ruta permitida con el mismo efecto; (3) leer la funcion que
         deberia tener la guarda, **incluidos sus comentarios**, antes de
         escribir una sola linea de reporte
marcador: usos=2 mato=1 evito=1
origen: 2026-11-26, mato la hipotesis de escalada por agregacion de
        ClusterRoles en Kubernetes.
        `pkg/registry/rbac/clusterrole/policybased/storage.go`, `Storage.Update`
        lineas 93-120: `ConfirmNoEscalationInternal` corre
        **incondicionalmente** contra el conjunto completo de reglas del
        **objeto resultante** (no contra un delta), asi que parchear solo
        `metadata.labels` de un ClusterRole poderoso sigue exigiendo tener
        todas sus reglas; y la guarda de `aggregationRule` exige `*` sobre
        `*.*` chequeando **el objeto nuevo Y el viejo**, asi que la regla no se
        puede quitar para escapar del chequeo. El comentario del codigo
        anticipa el ataque: "to change the aggregation rule, since it can
        gather anything and prevent tightening, requires `*` on `*.*`"

## Nota

La segunda condicion de muerte se agrego el 2026-11-26 y corrige a M01/G5. Una
**brecha en la documentacion** (la doc no advierte sobre el ataque) es senal
necesaria pero **no suficiente**: puede existir porque el codigo ya cierra el
problema y la advertencia es innecesaria. Despues de un `NOT FOUND` en G5 el
paso siguiente no es escribir, es **buscar la guarda**.

Donde buscar la guarda, en orden: la funcion que escribe el objeto, su hermana
de validacion, y **los comentarios de esas funciones**. En el caso de los
ClusterRoles el comentario describia el ataque completo. Leerlo costaba 2
minutos; no leerlo costo una hipotesis entera.
