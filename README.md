### Olá, eu sou o Pedro 👋

Estudante de Engenharia de Software na UFLA. Desenvolvo software com agentes de IA e trabalho com IoT e sistemas embarcados.

## Como eu desenvolvo

Trabalho com o Claude Code e um **time de 7 subagentes**, cada um com papel, modelo e limite de escrita próprios:

| Agente | Papel |
|---|---|
| produto | transforma ideias em briefs |
| arquiteto | desenha a solução e grava o plano |
| designer | especifica telas e revisa acessibilidade |
| dev | implementa uma etapa do plano |
| qa | prova critérios de aceite com testes |
| revisor | revisa o diff antes do commit |
| seguranca | AppSec e LGPD |

**Fluxo spec → plano → TDD.** O `produto` grava o brief, o `arquiteto` grava o plano em etapas, o `qa` escreve o teste que falha e o `dev` implementa até passar. `revisor` e `seguranca` leem o diff antes de cada commit.

**Hooks.** Cada agente tem um hook `PreToolUse` que bloqueia escrita fora do território dele: o arquiteto não edita código, o revisor e o seguranca são somente leitura, o designer não toca em regra de negócio nem em `.env`.

Os arquivos do time estão em [time-de-subagentes](https://github.com/Pedro-viniicius/time-de-subagentes).

## Em números

| | |
|---|---|
| Commits | **398** |
| Commits com o Claude como coautor | **369** |
| Repositórios | **17** |
| Testes automatizados | **462** |

## Projetos

- [moises](https://github.com/Pedro-viniicius/moises): painel para acompanhar e comandar sessões do Claude Code pelo celular, com comandos assinados por aparelho.
- [time-de-subagentes](https://github.com/Pedro-viniicius/time-de-subagentes): os 7 subagentes e os hooks que uso em todo projeto.
- [sussurro](https://github.com/Pedro-viniicius/sussurro)
- [trampo_ja](https://github.com/Pedro-viniicius/trampo_ja)
- [comercio_local](https://github.com/Pedro-viniicius/comercio_local)
- [ai-study-coach](https://github.com/Pedro-viniicius/ai-study-coach)

## Contato

[Currículo Lattes](http://lattes.cnpq.br/7426875261623595) · [Instagram](https://www.instagram.com/pedromarcal.dev)
