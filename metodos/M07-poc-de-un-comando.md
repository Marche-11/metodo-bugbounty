# M07 - El PoC corre con UN comando

id: M07
estado: activo
fase: G11
precondicion: cualquiera
costo: 30-90 min (es el unico costo que el sistema no baja)
mata-si: el triager tendria que resolver dependencias a mano para correrlo
chequeo: correr delegacion/T5-poc-un-comando.md; el resultado tiene que
         ejecutarse con `bash poc/run.sh` (o `python poc/run.py`) de punta a
         punta, sin instalar nada a mano, imprimiendo precondiciones, accion,
         resultado observable y una linea PASS/FAIL
marcador: usos=2 evito=0 fallo=2
origen: dos reportes de Pinterest se cerraron como "teoricos" **teniendo PoC
        funcional**, porque el triager no iba a resolver las dependencias a
        mano. El `fallo=2` es literal: el metodo existia como intencion y no
        como chequeo, y los dos reportes salieron igual

## Nota

El criterio no es "el PoC funciona", es "el PoC funciona en la maquina de otra
persona que no quiere pensar". Si el README dice "instala X y luego", ya murio.

## Un crash minimizado YA ES el PoC de un comando

Un crash minimizado con `cargo fuzz tmin` o `-minimize_crash=1` **ya es** el
PoC de un comando. No se escribe un PoC aparte: `poc/run.sh` compila el target
y le pasa el archivo del crash. Es la forma mas barata que existe en este
sistema de satisfacer G11, y es la razon por la que M11 existe.

## Capas de evidencia, porque el adjunto no basta

Un PoC adjunto no sirve si el triager no lo abre. Junto al script va, inline en
el reporte: el transcript de la corrida, y -si aplica- la cita del arreglo
reciente del propio vendor que confirma la clase.
