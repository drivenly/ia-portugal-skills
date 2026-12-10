# Pack de marketing para o Claude · IA Portugal

5 skills grátis que põem o Claude a trabalhar como o departamento de marketing de uma pequena empresa: conhece o teu negócio, escreve os textos do site, faz os posts das redes sociais, ajuda-te a aparecer nas respostas do ChatGPT e tira a "cara de IA" a tudo o que escreve.

As skills são dos respetivos autores (créditos no fim). A IA Portugal escolheu, testou e explicou.

## O que está no pack

| Skill | Para que serve |
|---|---|
| `product-marketing` | Faz-te perguntas sobre o negócio e cria uma ficha com clientes, posicionamento, concorrência e tom de voz. As outras skills leem esta ficha, por isso não tens de repetir tudo a cada pedido. Começa por aqui. |
| `copywriting` | Escreve ou melhora os textos do site e de páginas de venda: título, promessa, provas e botão. |
| `social` | Posts para Instagram, LinkedIn e Facebook, carrosséis, guiões de reels e calendário de publicações. |
| `ai-seo` | Ajuda o teu negócio a ser citado e recomendado nas respostas do ChatGPT, do Perplexity e da IA do Google. |
| `humanizer` | Reescreve textos com "cara de IA" para soarem naturais, sem mudar o que dizem. |

## Como instalar

Cola esta mensagem no Claude Code (na app do Claude no computador, aba Code):

```
Instala no Claude Code o pack de skills da IA Portugal: descarrega https://raw.githubusercontent.com/drivenly/ia-portugal-skills/main/downloads/pack-marketing-claude.zip e extrai as pastas do zip para ~/.claude/skills (no Windows, C:\Users\<utilizador>\.claude\skills; cria a pasta se não existir). No fim, diz-me que skills ficaram instaladas.
```

Alternativa para quem tem Git e Node.js:

```
npx skills add https://github.com/drivenly/ia-portugal-skills/tree/main/packs/pack-marketing-claude -g -a claude-code -y --copy
```

## Como usar

1. **Abre o Claude Code sempre na mesma pasta** (por exemplo, uma pasta "Marketing" no teu computador). A ficha do negócio fica guardada nessa pasta, em `.agents/product-marketing.md`.
2. **Começa pela ficha:** "Ajuda-me a criar a ficha de marketing do meu negócio." O Claude faz-te perguntas e guarda as respostas.
3. **Depois, pede o que precisares.** Exemplos:
   - "Reescreve o texto da página inicial do meu site para converter mais."
   - "Faz um calendário de posts para o Instagram para as próximas 2 semanas."
   - "O que tenho de mudar para o ChatGPT recomendar o meu negócio?"
   - "Tira a cara de IA a este texto: [cola o texto]."

As instruções das skills estão em inglês, mas o Claude responde em português. Algumas skills sugerem outras da mesma biblioteca que não estão neste pack; estão todas no repositório original do autor.

## Créditos e licenças

| Skill | Autor | Repositório original | Licença | Versão copiada |
|---|---|---|---|---|
| `product-marketing` | [Corey Haines](https://github.com/coreyhaines31) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | 2.2.3 · commit `e3c5fbb` (09/12/2026) |
| `copywriting` | [Corey Haines](https://github.com/coreyhaines31) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | 2.4.1 · commit `e3c5fbb` (09/12/2026) |
| `social` | [Corey Haines](https://github.com/coreyhaines31) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | 2.7.0 · commit `e3c5fbb` (09/12/2026) |
| `ai-seo` | [Corey Haines](https://github.com/coreyhaines31) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | 2.13.1 · commit `e3c5fbb` (09/12/2026) |
| `humanizer` | [Siqi Chen (blader)](https://github.com/blader) | [blader/humanizer](https://github.com/blader/humanizer) | MIT | 4.0.0 · commit `a32f244` (19/11/2026) |

As skills foram copiadas sem alterações. Cada pasta tem o ficheiro `LICENSE` original do autor. Da skill `humanizer` copiámos só o `SKILL.md` (a skill propriamente dita), sem os ficheiros de desenvolvimento do repositório.

---

Pack preparado pela [IA Portugal](https://iaportugal.pt) a 10/12/2026. Queres ajuda para pôr a IA a trabalhar no teu negócio? Fala connosco em [iaportugal.pt](https://iaportugal.pt).
