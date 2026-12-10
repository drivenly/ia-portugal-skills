# IA Portugal · Skills para o Claude

Packs de skills para o Claude, escolhidos, testados e explicados pela [IA Portugal](https://iaportugal.pt).

Cada pack está numa pasta dentro de `packs/` e acompanha um post das nossas redes sociais. Em `downloads/` está o zip de cada pack, pronto a instalar.

## Como instalar um pack

1. Abre o **Claude Code** no teu computador (por exemplo, na app do Claude, aba Code).
2. Cola a mensagem que recebeste da IA Portugal. Tem este formato:

   ```
   Instala no Claude Code o pack de skills da IA Portugal: descarrega https://raw.githubusercontent.com/drivenly/ia-portugal-skills/main/downloads/<nome-do-pack>.zip e extrai as pastas do zip para ~/.claude/skills (no Windows, C:\Users\<utilizador>\.claude\skills; cria a pasta se não existir). No fim, diz-me que skills ficaram instaladas.
   ```

3. Aceita os pedidos de permissão do Claude. Quando terminar, abre uma sessão nova e escreve `/skills` para ver as skills instaladas.

Não precisas de instalar nada antes.

### Alternativa para quem tem Git e Node.js

```
npx skills add https://github.com/drivenly/ia-portugal-skills/tree/main/packs/<nome-do-pack> -g -a claude-code -y --copy
```

## Créditos e licenças

Muitas skills destes packs foram criadas por outras pessoas e partilhadas com licenças que permitem redistribuí-las. Cada skill mantém a licença original do autor dentro da sua pasta, e o README de cada pack indica o autor, o repositório original e a licença.

Se és autor de uma skill incluída aqui e queres alguma alteração nos créditos, fala connosco em [iaportugal.pt](https://iaportugal.pt).

---

Novidades, dicas e exemplos de IA para o teu negócio: segue a IA Portugal nas redes sociais.
