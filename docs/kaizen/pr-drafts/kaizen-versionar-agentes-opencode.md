## Resumen
Versionar los agentes y comandos Kaizen locales de OpenCode (`.opencode/`) que estaban sin seguimiento en Gravital-Talk.

## Componente afectado
Gravital-Talk — configuración local de agentes OpenCode: `.opencode/agents/` y `.opencode/commands/` (49 archivos).

## Tipo de cambio
- [ ] enhancement
- [ ] bug
- [ ] tech-debt
- [x] documentation
- [ ] refactor

## Documentos relacionados
- `.kaizen/RULES.md` (K-4 flujo de trabajo: rama + descriptor + check + PR)
- `AGENTS.md`

## Plan de prueba
- `scripts/kaizen check`
- `find .opencode -type f | wc -l` → 49 archivos
- Escaneo de nombres de archivo con patrones de secreto antes de versionar (sin imprimir contenido)

## Impacto en calidad (ratchet)
- Cobertura: igual
- Advertencias: igual
- Deuda técnica: igual (8 <= 8)

## Criterios de salida que avanza
- Los 49 archivos de `.opencode/` quedan versionados en rama `kaizen/versionar-agentes-opencode`.
- `scripts/kaizen check` en verde.
- Sin secretos ni datos personales en los artefactos versionados.

## Aprendizaje
La configuración local de agentes debe versionarse con rama y descriptor; dejarla como archivos sueltos la hace invisible para la revisión.

## Cierre de issues
Closes: none

## Checklist
- [x] Compila
- [x] Pasa tests
- [x] `scripts/kaizen check` en verde
- [x] Documentación actualizada
- [x] Línea base no empeora
