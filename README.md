# 📘 ebook-humanizado — Skill para Claude Code

Skill que transforma o Claude Code em um criador de e-books humanizados, com estrutura profissional e geração de PDF.

## O que esta skill faz

- Guia a criação completa de um e-book do zero
- Aplica técnicas de escrita humanizada (voz pessoal, analogias, encorajamento)
- Monta estrutura de capítulos automaticamente
- Gera o arquivo PDF final com tipografia e layout profissional

## Como instalar

1. Baixe o arquivo `.skill` na seção [Releases](../../releases)
2. No Claude Code, instale com:

```
/install-skill ebook-humanizado.skill
```

Ou clone manualmente:

```bash
git clone https://github.com/prcelinousa-ops/ebook-humanizado.git ~/.claude/skills/ebook-humanizado
```

## Como usar

Basta pedir ao Claude em linguagem natural:

- "Criar um e-book sobre finanças para iniciantes"
- "Gerar um guia completo sobre oração"
- "Quero escrever um livro digital sobre marketing no Instagram"

O Claude detecta automaticamente e usa esta skill.

## Estrutura

```
ebook-humanizado/
├── SKILL.md                          # Skill principal
└── references/
    ├── pdf-generation.md             # Guia de geração de PDF com ReportLab
    └── humanizacao.md                # Banco de frases e ganchos humanizados
```

## Autor

Criado por **Celino Alves**
