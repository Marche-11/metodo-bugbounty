# M05 - Probar, no asumir: la capa que autoriza no es la que admite

id: M05
estado: activo
fase: G9
precondicion: tipo=repo,programa
costo: variable (puede exigir laboratorio: `kind` en un Codespace)
mata-si: lo que concede la capa que medi lo deniega una capa posterior
chequeo: nombrar la capa que la herramienta consulto y la capa que decide de
         verdad; si no son la misma, intentar la operacion REAL y leer el error
marcador: usos=1 evito=1
origen: 2026-11-24, Kubernetes. `kubectl auth can-i` contesto `yes` a
        `create pods` y a `patch nodes` para una identidad de nodo.
        NodeRestriction -que es un plugin de **admision**, y corre DESPUES de
        la autorizacion- los nego al intentarlos de verdad. Reportar desde el
        chequeo de autorizacion habria sido un falso positivo

## Nota

`auth can-i` no miente: contesta exactamente la pregunta que se le hizo, que es
"la capa de authz lo permite?". El error fue leer esa respuesta como "el
sistema lo permite". Toda herramienta que responde si/no sobre permisos
responde por **una sola capa**, y hay que saber cual.

Generalizacion barata: ante cualquier respuesta afirmativa de una herramienta
de permisos, preguntar **que mas corre despues**. En Kubernetes: authn ->
authz -> admision mutante -> admision validante. En un repo: validacion de
cliente -> validacion de servidor -> invariantes del almacenamiento.
