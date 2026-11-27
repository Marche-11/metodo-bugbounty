# M08 - Los metadatos del programa mienten

id: M08
estado: activo
fase: G1 (y G2)
precondicion: plataforma=h1
costo: 5 min
mata-si: el **texto** de la politica dice que no hay recompensa monetaria, o un
         conteo cae en multiplo exacto del tamano de pagina (listado truncado,
         la medicion no vale)
chequeo: leer el texto de la politica en `_politicas/<programa>.md`, no el campo
         de la API; y para todo conteo paginado, comprobar si el total es
         multiplo exacto del `per_page` - si lo es, pedir la pagina siguiente
         antes de creerle
marcador: usos=4 evito=2
origen: dos formas distintas del mismo error.
        (1) Los campos `offers_bounties`/`base_bounty` de HackerOne reportaron
            $500 para `ruby`, cuya politica dice textualmente "without
            monetary rewards".
        (2) Un barrido paginado que termina en multiplo exacto del tamano de
            pagina esta truncado: este bug en el propio `recon.py` subreporto el
            espacio de oportunidad por 7x (el directorio tenia 6343 programas =
            64 paginas, y la herramienta traia 14 por defecto).
        Dato positivo 2026-11-26: Kubernetes devolvio 84 activos, que no es
        multiplo de 100, asi que ese listado si estaba completo

## Nota

Las dos formas se juntan en un solo metodo porque las dos son "le crei a un
dato derivado en vez de a la fuente". El campo de la API es un dato derivado de
la politica; un conteo de una pagina es un dato derivado del listado.

El multiplo exacto no prueba truncamiento: es una **senal de que la medicion no
es confiable**. El dato de Kubernetes es la otra cara: cuando el total no es
multiplo, el listado se puede dar por completo y se ahorra la verificacion.
