# M09 - El cuello de botella es elegir objetivo, no auditar

id: M09
estado: activo
fase: G3
precondicion: cualquiera
costo: 10 min
mata-si: hay endurecimiento activo - equipo de AppSec, sprints de seguridad de
         memoria, comentarios de auditoria numerados, CI endurecido
chequeo: leer los ultimos 20-30 commits y los workflows de CI buscando senales
         de endurecimiento; y la senal inversa, que es la que se busca:
         mantenido pero sin endurecer (dependabot, typos, bumps de version)
marcador: usos=8 mato=0
origen: a lo largo de ~31 hipotesis refutadas, **ninguna murio por falta de
        capacidad tecnica**. Murieron porque el codigo estaba bien. Todo
        objetivo que paga y tiene codigo auditable mostro endurecimiento
        activo: equipo de AppSec, sprints de memoria (`ruby/ruby`, 17-20 nov),
        comentarios de auditoria numerados (1win), CI endurecido
        (`workflow-hardening.yml`). **"Real" no es "pagable"**.
        Dato positivo 2026-11-26: `kubernetes/git-sync` esta en modo
        mantenimiento - sus ultimos 8 commits son bumps de dependabot, arreglos
        de typos y una subida de version de Go. Esa es la senal que se busca

## Nota

`mato=0` con `usos=8` no significa que el metodo no sirva: significa que la
compuerta esta escrita como filtro de descarte y se usa como **buscador de
senal positiva**. Lo que produjo valor no fue matar candidatos, fue encontrar
`git-sync`.

Si al llegar a `usos=10` sigue en `mato=0`, no se retira sin antes reescribir
el `mata-si` en terminos de la senal que de verdad se busca: ausencia de
endurecimiento con mantenimiento vivo.
