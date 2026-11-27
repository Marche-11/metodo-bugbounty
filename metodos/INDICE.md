# Indice de metodos

Ordenado por `mato` descendente: el que mas mata se lee primero. Una fila por
metodo, una linea. Esto es lo UNICO que una sesion carga entero; los archivos
de metodo se cargan selectivamente con `cargar.py`.

| id | metodo | fase | precondicion | costo | mata-si (resumen) | marcador | ultimo-uso |
|---|---|---|---|---|---|---|---|
| M01 | Doc propia del proyecto primero | G5 | tipo=repo | 1 delegada | la clase ya esta admitida con mitigacion asignada al operador | usos=5 mato=3 fallo=0 | 2026-11-26 |
| M03 | Cluster de parches en un dia = auditoria externa ya barrio | G4 | tipo=repo | 30 s | >=5 arreglos de clases no relacionadas en una misma fecha | usos=9 mato=1 fallo=0 | 2026-11-26 |
| M02 | Empezar por el parche, no por el repo | G6 | tipo=repo | 1 delegada | no hay parches de seguridad recientes: no hay pista, no auditar en frio | usos=3 mato=1 fallo=0 | 2026-11-26 |
| M04 | Un negativo uniforme necesita control positivo | G8 | cualquiera | 2 min | (no mata: evita) no puedo exhibir un conocido-positivo que la misma busqueda si encuentra | usos=7 evito=5 fallo=1 | 2026-11-26 |
| M05 | Probar, no asumir: la capa que autoriza != la que admite | G9 | tipo=repo,programa | variable | el permiso lo concede authz pero lo niega una capa posterior | usos=1 evito=1 | 2026-11-24 |
| M06 | Bug de validacion != vulnerabilidad sin cruce de privilegio | G10 | cualquiera | 10 min | existe una ruta ya permitida que logra el mismo efecto, **o el codigo ya tiene la guarda que la doc no menciona** | usos=2 mato=1 evito=1 | 2026-11-26 |
| M07 | El PoC corre con UN comando | G11 | cualquiera | 30 min | el triager tendria que resolver dependencias a mano | usos=2 evito=0 fallo=2 | — |
| M08 | Los metadatos del programa mienten | G1 | plataforma=h1 | 5 min | la politica dice que no paga, o el conteo es multiplo exacto de pagina | usos=4 evito=2 | 2026-11-26 |
| M09 | El cuello de botella es elegir objetivo, no auditar | G3 | cualquiera | 10 min | endurecimiento activo: AppSec, sprints de memoria, comentarios de auditoria, CI endurecido | usos=8 mato=0 | 2026-11-26 |
| M10 | Un negativo que importa se produce con CodeQL, no con grep | EC1 | tipo=repo | ~8 core-h | (no mata: evita) la consulta no halla hermanas **y** si halla el caso pre-parche | usos=0 **en-prueba** | — |
| M11 | Fuzzear solo codigo recien agregado o poco transitado | EC2 | lenguaje=rust,c | 24 core-h | el objetivo ya esta en OSS-Fuzz y la ruta es transitada, **o el lenguaje tiene memoria segura y el techo es un panic** | usos=2 mato=0 | 2026-11-26 |

**Correccion 2026-11-26 (M01/G5):** una brecha en la documentacion es senal
**necesaria pero no suficiente**. Puede existir porque el codigo ya cierra el
problema y la advertencia es innecesaria. Despues de un `NOT FOUND` en G5, el
paso siguiente es G10: buscar la guarda en el codigo. Caso: agregacion de
ClusterRoles, 2026-11-26.

**Arreglo 2026-11-26:** T1 pedia no auditar codigo y a la vez inventariar
comportamiento no documentado del codigo. Contradictorio; un delegado freno la
tarea (PR #22) con razon. Se partio en T1 (solo doc) y T1b (la brecha, con
permiso de leer codigo). M01 no cambia: cambio su plantilla.

**Dia 2 hecho 2026-11-26:** M02..M11 existen como archivos propios. Falta
`cargar.py` y la linea `0/180` de `bitacora/HORAS.md`.

**Dia 3 hecho 2026-11-26:** `canales/CT-go-controlplane.md` y
`canales/CT-rust-anchor.md`. Los otros cuatro tipos se escriben cuando aparezca
un objetivo de ese tipo.

**M04, uso 6 (2026-11-26):** en G7 de git-sync, un primer barrido de la API de
symlinks uso un glob (`pkg/**/*.go`) que no entra en subdirectorios. Se repitio
el barrido sobre el arbol entero antes de escribir el `NOT FOUND`. El negativo
sobrevivio (los mismos 4 usos), pero la primera medicion no lo sostenia.

**Canales nuevos pendientes de subir a la plantilla (de G7 de git-sync):**
argv de subprocesos, atomicidad de la publicacion, y hooks (cwd + entorno
heredado) son genericos y deberian entrar en `CT-go-controlplane.md`. Ver
`decision/candidatos/2026-11-26-git-sync-canales.md`.

**Nota sobre M07:** un crash minimizado por `cargo fuzz tmin` o
`-minimize_crash=1` **ya es** el PoC de un comando. No se escribe PoC aparte:
`poc/run.sh` compila el target y le pasa el archivo del crash.
