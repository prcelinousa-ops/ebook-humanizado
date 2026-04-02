---
name: ebook-humanizado
description: >
  Use this skill whenever the user wants to create, write, generate, or produce an e-book, digital book, or long-form educational content. Triggers include: "criar e-book", "gerar e-book", "escrever livro digital", "make an ebook", "write an ebook", "digital product", "produto digital em PDF", "guia completo", "manual completo", or any request to produce a downloadable educational document with multiple chapters. Also trigger when the user wants to write content that is humanized, conversational, or educational in tone, especially for beginners or intermediate audiences. Use this skill even if they don't say "e-book" explicitly — phrases like "quero criar um guia para vender online" or "escreva um livro sobre X para iniciantes" should also trigger this skill.
---

# E-book Humanizado — Skill de Criação

## Filosofia Central

Um e-book humanizado **não é um manual técnico**. É uma conversa entre autor e leitor. O objetivo é que o leitor sinta que está recebendo orientação de um amigo especialista — não lendo uma enciclopédia.

Princípios fundamentais:
- **Voz em 1ª pessoa ou 2ª pessoa direta** ("você vai aprender", "vamos fazer juntos")
- **Analogias do cotidiano** para explicar conceitos complexos
- **Pausas emocionais** — frases curtas de encorajamento entre seções densas
- **Histórias e exemplos reais** antes de definições
- **Evitar jargão** sem explicação imediata
- **Ritmo variado** — alterna parágrafos curtos e longos para não cansar

---

## Fluxo de Criação

### Passo 1 — Levantamento (se o usuário não forneceu)

Perguntar ao usuário:
1. **Tema principal** do e-book
2. **Público-alvo** (iniciante, intermediário, avançado)
3. **Objetivo do leitor** ao terminar de ler ("o que ele vai conseguir fazer?")
4. **Tom desejado** (inspiracional, prático, técnico-amigável, motivacional)
5. **Extensão estimada** (curto: ~20 págs, médio: ~50 págs, longo: 80+ págs)
6. **Plataforma de venda** (Hotmart, Gumroad, Instagram, etc.) — influencia CTA final

Se o usuário já forneceu essas informações, **não perguntar novamente** — ir direto para o Passo 2.

---

### Passo 2 — Estrutura de Capítulos

Montar estrutura antes de escrever. Formato padrão:

```
Capa
Página de Rosto (título, autor, ano)
Sumário
Introdução — Por que este e-book existe (voz pessoal)
Capítulo 1 — [Fundação / O problema que resolve]
Capítulo 2 — [Conceitos essenciais]
Capítulo 3 — [Prática / Como fazer]
Capítulo 4 — [Erros comuns e como evitar]
Capítulo 5 — [Próximos passos / Nível avançado]
Conclusão — Mensagem final motivacional
Bônus (opcional) — Checklist / Plano de ação / Ferramentas
Sobre o Autor
CTA Final (link de contato, produto, redes sociais)
```

Adaptar conforme o tema. Apresentar estrutura ao usuário **antes de escrever** para aprovação.

---

### Passo 3 — Escrita Humanizada

#### Modelo de abertura de capítulo (humanizado):
```
Capítulo X — [Título chamativo]

[Frase de gancho — pergunta ou afirmação provocativa]

[Micro-história ou situação do cotidiano que o leitor reconhece]

[Transição para o conteúdo: "É exatamente sobre isso que vamos falar agora."]

[Conteúdo principal]
```

#### Técnicas de humanização obrigatórias:

1. **Frases de validação emocional** — ex.: "Se você chegou até aqui, já está à frente de 90% das pessoas."
2. **Perguntas retóricas** — ex.: "Você já tentou fazer X e sentiu que estava perdido? Eu também."
3. **"Vamos juntos"** — usar linguagem de parceria, não de professor para aluno
4. **Resumos no final de cada capítulo** — "O que você aprendeu aqui:"
5. **Caixas de destaque** — marcar com `> 💡 DICA:` ou `> ⚠️ ATENÇÃO:` para quebrar o ritmo

#### Comprimento por seção:
- Introdução: 300–500 palavras
- Cada capítulo: 500–1200 palavras
- Conclusão: 200–400 palavras

---

### Passo 4 — Geração do PDF

Usar **ReportLab** com tipografia cuidadosa. Seguir o guia em `references/pdf-generation.md`.

Elementos visuais obrigatórios:
- Fonte principal: **Helvetica** ou registrar fonte TTF customizada
- Cor de destaque: definida pelo usuário ou usar `#2563EB` (azul profissional) como padrão
- Cabeçalho em cada página: título do capítulo atual
- Rodapé: número de página + nome do e-book
- Margens generosas: 2.5cm em todos os lados
- Espaçamento entre linhas: 1.5
- Capa separada com fundo colorido

---

### Passo 5 — Revisão e Entrega

Antes de gerar o PDF final:
- [ ] Verificar se todos os caracteres especiais (ã, ç, é, ê, ó, ú) renderizam corretamente
- [ ] Confirmar que sumário reflete os títulos reais dos capítulos
- [ ] Verificar que CTA final tem os dados corretos do autor
- [ ] Testar que o PDF abre sem erros

Entregar ao usuário:
1. O arquivo `.pdf` via `present_files`
2. Resumo: quantidade de páginas, capítulos, palavras estimadas

---

## Checklist de Qualidade — E-book Humanizado

Use este checklist internamente antes de entregar:

- [ ] Cada capítulo começa com gancho (não com definição)
- [ ] Há pelo menos 1 analogia por capítulo
- [ ] Há pelo menos 1 frase de encorajamento por capítulo
- [ ] Nenhum parágrafo tem mais de 6 linhas
- [ ] Há variação de ritmo (frases curtas e longas alternadas)
- [ ] O leitor sabe o que vai conseguir FAZER ao terminar cada capítulo
- [ ] A conclusão termina com mensagem de esperança ou desafio concreto

---

## Referências

- `references/pdf-generation.md` — Código ReportLab completo com estilos, fontes e layout
- `references/humanizacao.md` — Banco de frases humanizadas, ganchos e CTAs por nicho
