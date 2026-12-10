# Pack de teste: instalação

Pack interno da IA Portugal para testar a instalação. Não foi divulgado. Testado a 10/12/2026 no Claude Code da app de computador (Windows): instalação pela mensagem abaixo, sem Git nem Node.js.

## Skills

| Skill | Para que serve |
|---|---|
| `resumo-de-reuniao` | Transforma notas soltas de uma reunião num resumo com decisões, tarefas, responsáveis e prazos. |
| `resposta-a-avaliacoes` | Escreve respostas educadas a avaliações de clientes (Google, Booking, redes sociais). |

## Instalar no Claude Code

Cola esta mensagem no Claude Code (na app do Claude no computador, aba Code):

```
Instala no Claude Code o pack de skills da IA Portugal: descarrega https://raw.githubusercontent.com/drivenly/ia-portugal-skills/main/downloads/teste-instalacao.zip e extrai as pastas do zip para ~/.claude/skills (no Windows, C:\Users\<utilizador>\.claude\skills; cria a pasta se não existir). No fim, diz-me que skills ficaram instaladas.
```

Alternativa para quem tem Git e Node.js:

```
npx skills add https://github.com/drivenly/ia-portugal-skills/tree/main/packs/teste-instalacao -g -a claude-code -y --copy
```

## Créditos

As duas skills foram feitas pela IA Portugal.
