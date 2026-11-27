# Secuencia de compuertas - fuente unica de verdad

De mas barata a mas cara. Cada compuerta puede matar al candidato. El objetivo
explicito es **descartar rapido y seguido**: con cero reportes aceptados y un
problema de accuracy en HackerOne, un envio invalido cuesta mas de lo que un
envio marginal puede ganar.

Por candidato se abre `decision/candidatos/<fecha>-<target>.md` con esta tabla
y se llena de arriba hacia abajo. **Si una compuerta mata, se escribe la causa
y se cierra el archivo. No se sigue bajando.**

| # | compuerta | metodo | costo | quien | mata si |
|---|---|---|---|---|---|
| G0 | Alcance y autorizacion | - | 5 min | **marche11** | no existe `scope/<programa>.md` en el repo de investigacion; sin eso Copilot se niega, y esta bien que se niegue |
| G1 | Paga de verdad? | M08 | 5 min | sesion | el **texto** de la politica dice que no hay recompensa monetaria (`offers_bounties` dio $500 para `ruby`, cuya politica dice "without monetary rewards") |
| G2 | Barrera de entrada | M08 | 2 min | **marche11, no la sesion** | **cualquier requisito de Signal lo bloquea, incluso `0.0`**, porque no tiene trial reports. Solo sirven los programas con `target_signal` negativo o inexistente: **14 de 217**. La elegibilidad propia NO es consultable sin autenticacion -- `submission_state: open` es el estado del PROGRAMA. marche11 abre la pagina y mira si dice "Signal Requirement that you currently do not meet" |
| G3 | Endurecimiento del objetivo | M09 | 10 min | sesion | hay equipo de AppSec, sprints de memoria, comentarios de auditoria numerados o CI endurecido. "Real" no es "pagable" |
| G4 | Distribucion de fechas de parches | M03 | 30 s | delegable | >=5 arreglos de seguridad de clases no relacionadas en una misma fecha |
| G5 | Doc propia del proyecto | M01 | 1 delegada | delegable + **juicio** | la clase ya esta admitida como esperada, limitacion conocida, o responsabilidad del operador. La **interpretacion** es tuya, no del delegado |
| G6 | Hay parche del que partir? | M02 | 1 delegada | delegable | no hay arreglos de seguridad en 6 meses. Sin pista no se audita en frio: en frio fue 0 de 9 |
| G7 | Declarar cobertura de canales | Parte B | 15 min | sesion | no mata. Produce la lista de canales y la cola de los no cubiertos |
| **EC** | **Etapa de computo** | M10, M11 | 8-24 core-h | Codespace | no mata por si sola, pero **solo se entra si el candidato sobrevivio G0-G7**. Es el unico gasto caro y va detras de todo lo barato, a proposito |
| G8 | Control positivo del negativo | M04, M10 | 2 min | **marche11** | un resultado uniformemente negativo que no sobrevive al control conocido-positivo |
| G9 | Capa comprobada = capa real | M05 | variable | **marche11** | lo que concede la capa que medi lo deniega una capa posterior (`auth can-i` decia `yes`; NodeRestriction, que es admision, lo negaba) |
| G10 | Cruce de privilegio | M06 | 10 min | **marche11** | existe una ruta ya permitida que logra el mismo efecto: es bug de validacion, no vulnerabilidad |
| G11 | PoC de un comando | M07 | 30-90 min | marche11 | el triager tendria que resolver dependencias a mano. Dos reportes de Pinterest cerrados como "teoricos" **con PoC real** por esto |
| G12 | ESTE programa paga ESTO? | M08+M09 | 15 min | **marche11** | el impacto no cruza el umbral de la tabla de recompensas, o cae en una exclusion |

## Dos notas sobre el orden

**G4 antes de G5 y G6**, aunque M01 sea el que mas mato: G4 cuesta 30 segundos
de `git log` y G5/G6 cuestan una llamada delegada cada una. Lo barato primero,
siempre.

**G1 y G2 antes de tocar codigo.** Los tres reportes que murieron por
documentacion al menos eran de programas reales. Auditar un programa que no
paga es peor: ni siquiera hay premio si todo sale bien.

## Comando de G4, sin clonar el arbol

Guardado como `decision/g4.sh` para no pelear con el escapado. Uso:

    bash decision/g4.sh kubernetes/kubernetes

Si una sola fecha concentra 5 o mas: **candidato muerto en G4.**
