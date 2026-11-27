# M03 - Un cluster de parches en un dia = una auditoria externa ya barrio el arbol

id: M03
estado: activo
fase: G4
precondicion: tipo=repo
costo: 30 s (`bash decision/g4.sh <org>/<repo>`)
mata-si: >=5 arreglos de seguridad de clases NO relacionadas concentrados en
         una misma fecha
chequeo: `bash decision/g4.sh <org>/<repo>`; si una sola fecha concentra 5 o
         mas, leer los titulos y confirmar que son clases distintas (no 5
         commits del mismo arreglo partido en pedazos)
marcador: usos=9 mato=1 fallo=0
origen: 2026-11-26, `1win-token/1win-token-solana-programs`: 8 arreglos de
        seguridad el 2026-09-16, de clases sin relacion entre si (limites
        temporales, validacion de direccion on-curve, destino de
        transferencias, autoridad de cuenta, campos de evento). Una auditoria
        en frio y un barrido de hermanas dieron 0 cada uno, por la misma causa:
        un auditor pagado ya habia barrido clase por clase. Dato de contraste:
        `kubernetes/kubernetes` tiene como maximo 4 en una misma fecha y
        repartidos en el tiempo - mantenimiento organico, pasa

## Nota

El umbral son 5 y la condicion es **clases no relacionadas**. Cinco commits de
la misma clase el mismo dia es un arreglo partido en pedazos: eso no mata, y
hasta puede ser la firma que M02 busca.

## Corolario: vale volver en 6-12 meses

El cluster dice que el arbol **estaba** barrido en esa fecha, no que lo este
hoy. Los commits utiles son los que aterrizan **despues** del cluster: codigo
nuevo que el auditor no vio, escrito por el mismo equipo. El candidato muerto
en G4 no se borra de la cola: se le pone fecha de revision.
