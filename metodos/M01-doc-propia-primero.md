# M01 - Leer la doc de seguridad del propio proyecto antes de auditar codigo

id: M01
estado: activo
fase: G5
precondicion: tipo=repo
costo: 1 llamada delegada (~5 min de espera, 0 de mi presupuesto)
mata-si: la clase de ataque ya esta declarada como comportamiento esperado,
         limitacion conocida, o responsabilidad del operador/usuario
chequeo: correr delegacion/T1-filtro-contrato.md sobre el repo; buscar
         SECURITY.md, docs/security*, secciones "Risks", "Limitations",
         "Caveats", "Considerations" del README y docs/
marcador: usos=3 mato=3 fallo=0 evito=0
origen: 2026-11-23/24 - tres hallazgos tecnicamente correctos murieron aqui:
        Rails (actiontext/lib/action_text/content.rb: el markdown requiere
        saneamiento posterior), Kubernetes (pagina "Process ID Limits And
        Reservations", estable desde v1.20, asigna la mitigacion al operador),
        claude-code-action (docs/security.md:95,106,111: los issues no estan
        bloqueados y el texto de un contribuyente externo "can still steer
        Claude")

## Nota

Lo que vale no es solo lo que la doc admite, es **la brecha**: comportamiento
relevante para seguridad que el codigo implementa y la doc no menciona. Ahi
vive un reporte vivo. Pedirlo explicito como punto (4) de T1.

## Los tres pasajes que mataron, textuales

**Rails** - `actiontext/lib/action_text/content.rb:146-152`:
> "Markdown renderers do not all parse Markdown the same way, so HTML rendered
> from the Markdown should not be displayed in browsers without additional
> sanitization"

**Kubernetes** - `kubernetes.io/docs/concepts/policy/pid-limiting/`, estable
desde v1.20:
> "it is trivial to hit the task limit without hitting any other resource
> limits, which can then cause instability to a host machine"

...y documenta `--pod-max-pids` / `PodPidsLimit` mas `--system-reserved`/
`--kube-reserved` con `pid=<n>` como la mitigacion, del administrador.

**claude-code-action** - `docs/security.md`:
- :95 "Events that don't name a pull request, such as `issues`,
  `workflow_dispatch`, `repository_dispatch` and `schedule`" (no cubiertos por
  la compuerta de forks)
- :106 "Issues and pull requests from authors with write access are not
  affected."
- :111 "Text can still steer Claude. On an issue or a trusted author's pull
  request these commands stay allowed, so text from an outside contributor
  could try to get Claude to edit a file and then run it."

## Interpretacion: esto no se delega

El delegado trae las citas. **Decidir si el pasaje cubre tu caso concreto es
juicio tuyo.** Un descargo generico sobre "configure su cluster" no mata un
hallazgo donde el default inseguro no se puede cambiar; un descargo que nombra
tu exacto vector, si.
