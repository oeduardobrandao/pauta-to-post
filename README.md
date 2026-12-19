# pauta-to-post

Skill do Claude que transforma um pilar da estratégia do cliente e um assunto em um post de
Instagram: carrossel, roteiro de reels ou post estático. Ela lê a estratégia, o briefing e os
posts de melhor resultado no [Mesaas](https://www.mesaas.com.br) e, com a sua confirmação, salva
o texto como rascunho.

**Precisa do conector do Mesaas ligado ao Claude.** Sem ele, a skill não tem de onde ler os dados.

## Instalar no Claude

1. Baixe o [pauta-to-post.zip](https://github.com/oeduardobrandao/pauta-to-post/releases/latest/download/pauta-to-post.zip). Não descompacte.
2. Abra [suas skills no Claude](https://claude.ai/customize/skills/yours), escolha adicionar e envie o arquivo.
3. Ligue a skill e peça: "crie um carrossel para [cliente]".

## Instalar no Claude Code

```bash
curl -fsSL -o /tmp/pauta-to-post.zip https://github.com/oeduardobrandao/pauta-to-post/releases/latest/download/pauta-to-post.zip && mkdir -p ~/.claude/skills && unzip -o /tmp/pauta-to-post.zip -d ~/.claude/skills
```

Os exemplos da skill são fictícios.
