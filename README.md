# skills

agent skills i've created, adapted, and/or use in my daily workflow.

## context

a curated collection of self-contained agent skills, separate from my personal agent configuration. documentation is in english; output language depends on the request and each skill's instructions.

## goal

share useful skills with clear requirements and traceable sources.

## included skills

- [whatsapp-format](skills/whatsapp-format/SKILL.md): prepare whatsapp messages and convert common markdown formatting while preserving the requested language. includes a python 3 converter with no third-party dependencies.
- [unslop-pt-br](skills/unslop-pt-br/SKILL.md): a brazilian portuguese adaptation. see its [source record](skills/unslop-pt-br/SOURCE.md) and [license](skills/unslop-pt-br/LICENSE) for provenance and attribution.

## recommended third-party skills

- [frontend-design](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design) from Anthropic helps plan and build interfaces around a distinct visual direction. this collection includes a [copy of the original skill](skills/frontend-design/SKILL.md), its [Apache-2.0 license](skills/frontend-design/LICENSE.txt), and [source record](skills/frontend-design/SOURCE.md).
- [unslop-ui](https://github.com/una/unslop-ui) by Una Kravets checks interfaces for common ai-generated patterns. this collection includes a [copy of the original skill](skills/unslop-ui/SKILL.md), its [license](skills/unslop-ui/LICENSE), and [source record](skills/unslop-ui/SOURCE.md).
- [unslop](https://github.com/cursor/plugins/blob/2f87c854fe3e2fcda44ca86b46ede35aad3c46b7/pstack/skills/unslop/SKILL.md) from Cursor's pstack plugin removes common ai writing patterns. this collection includes a [pinned copy](skills/unslop/SKILL.md), its [license](skills/unslop/LICENSE), and [source record](skills/unslop/SOURCE.md).

## constraints

skills live directly under `skills/<name>/`. copy the complete folder you want into your agent's supported skills directory. discovery and invocation depend on the agent. installation does not configure integrations or authorize sending messages.

each skill keeps its source record and applicable license inside its folder, so they accompany individual copies. original material is mit-licensed; third-party material, when included, retains its own licenses and notices. the root [license](LICENSE) does not replace third-party licenses.

## examples

with the skill installed, ask: "format this announcement for whatsapp without translating it."

to run the converter directly from this repository:

```bash
python3 skills/whatsapp-format/scripts/to_whatsapp.py input.md -o whatsapp.txt
```

review the result before sending. the converter handles common markdown patterns; complex markup may need manual adjustment. without a suitable integration, the agent prepares text for you to copy and send.
