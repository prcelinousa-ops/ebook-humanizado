# PDF Generation — ReportLab Guide para E-books Humanizados

## Setup inicial

```python
import os
from reportlab.lib.pagesizes import A4
from reportlab.lib import colors
from reportlab.lib.units import cm
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.enums import TA_LEFT, TA_CENTER, TA_JUSTIFY
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, PageBreak,
    HRFlowable, Table, TableStyle, KeepTogether
)
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont

# Instalar se necessário:
# pip install reportlab --break-system-packages
```

---

## Configuração de Página

```python
PAGE_W, PAGE_H = A4  # 595.27 x 841.89 points

MARGIN = 2.5 * cm
ACCENT_COLOR = colors.HexColor("#2563EB")   # Azul padrão — substituir pela cor do e-book
DARK_COLOR   = colors.HexColor("#1E293B")
GRAY_COLOR   = colors.HexColor("#64748B")
LIGHT_BG     = colors.HexColor("#F1F5F9")
```

---

## Estilos Tipográficos

```python
def build_styles(accent=None):
    if accent:
        global ACCENT_COLOR
        ACCENT_COLOR = colors.HexColor(accent)

    styles = getSampleStyleSheet()

    styles.add(ParagraphStyle(
        name='EbookTitle',
        fontName='Helvetica-Bold',
        fontSize=28,
        leading=36,
        textColor=ACCENT_COLOR,
        alignment=TA_CENTER,
        spaceAfter=12,
    ))

    styles.add(ParagraphStyle(
        name='EbookSubtitle',
        fontName='Helvetica',
        fontSize=14,
        leading=20,
        textColor=GRAY_COLOR,
        alignment=TA_CENTER,
        spaceAfter=8,
    ))

    styles.add(ParagraphStyle(
        name='ChapterTitle',
        fontName='Helvetica-Bold',
        fontSize=22,
        leading=28,
        textColor=ACCENT_COLOR,
        spaceBefore=20,
        spaceAfter=14,
    ))

    styles.add(ParagraphStyle(
        name='SectionTitle',
        fontName='Helvetica-Bold',
        fontSize=14,
        leading=20,
        textColor=DARK_COLOR,
        spaceBefore=16,
        spaceAfter=8,
    ))

    styles.add(ParagraphStyle(
        name='BodyText',
        fontName='Helvetica',
        fontSize=11,
        leading=18,        # espaçamento 1.5
        textColor=DARK_COLOR,
        alignment=TA_JUSTIFY,
        spaceAfter=10,
    ))

    styles.add(ParagraphStyle(
        name='Highlight',
        fontName='Helvetica-Oblique',
        fontSize=11,
        leading=18,
        textColor=DARK_COLOR,
        backColor=LIGHT_BG,
        borderPad=10,
        spaceBefore=10,
        spaceAfter=10,
        leftIndent=20,
        rightIndent=20,
    ))

    styles.add(ParagraphStyle(
        name='BulletItem',
        fontName='Helvetica',
        fontSize=11,
        leading=17,
        textColor=DARK_COLOR,
        leftIndent=20,
        bulletIndent=10,
        spaceAfter=4,
    ))

    styles.add(ParagraphStyle(
        name='ChapterSummary',
        fontName='Helvetica-Bold',
        fontSize=11,
        leading=17,
        textColor=ACCENT_COLOR,
        spaceAfter=4,
    ))

    return styles
```

---

## Cabeçalho e Rodapé

```python
class EbookTemplate:
    def __init__(self, title, author, accent_color="#2563EB"):
        self.title = title
        self.author = author
        self.accent = colors.HexColor(accent_color)

    def header_footer(self, canvas, doc):
        canvas.saveState()
        w, h = A4

        # Linha de cabeçalho
        canvas.setStrokeColor(self.accent)
        canvas.setLineWidth(0.5)
        canvas.line(MARGIN, h - MARGIN + 5, w - MARGIN, h - MARGIN + 5)

        # Título do e-book no cabeçalho
        canvas.setFont("Helvetica", 8)
        canvas.setFillColor(colors.HexColor("#94A3B8"))
        canvas.drawString(MARGIN, h - MARGIN + 10, self.title)

        # Número de página no rodapé
        canvas.setFont("Helvetica", 9)
        canvas.setFillColor(colors.HexColor("#64748B"))
        page_num = str(doc.page)
        canvas.drawCentredString(w / 2, MARGIN - 15, page_num)

        # Nome do autor no rodapé direito
        canvas.drawRightString(w - MARGIN, MARGIN - 15, f"© {self.author}")

        canvas.restoreState()
```

---

## Capa do E-book

```python
def build_cover(title, subtitle, author, accent_hex="#2563EB"):
    accent = colors.HexColor(accent_hex)
    dark   = colors.HexColor("#0F172A")
    elements = []

    # Fundo colorido simulado com retângulo (ReportLab platypus não tem fundo de página fácil)
    # Usar abordagem com Table como bloco de cor
    cover_table = Table(
        [[Paragraph(
            f'<font color="white"><b>{title}</b></font>',
            ParagraphStyle('CoverTitle', fontName='Helvetica-Bold',
                           fontSize=32, leading=42, alignment=TA_CENTER)
        )]],
        colWidths=[PAGE_W - 2 * MARGIN],
        rowHeights=[200]
    )
    cover_table.setStyle(TableStyle([
        ('BACKGROUND', (0,0), (-1,-1), accent),
        ('VALIGN', (0,0), (-1,-1), 'MIDDLE'),
        ('TOPPADDING', (0,0), (-1,-1), 40),
        ('BOTTOMPADDING', (0,0), (-1,-1), 40),
        ('LEFTPADDING', (0,0), (-1,-1), 30),
        ('RIGHTPADDING', (0,0), (-1,-1), 30),
    ]))

    elements.append(Spacer(1, 2 * cm))
    elements.append(cover_table)
    elements.append(Spacer(1, 1.5 * cm))

    styles = build_styles(accent_hex)
    elements.append(Paragraph(subtitle, styles['EbookSubtitle']))
    elements.append(Spacer(1, 2 * cm))

    elements.append(HRFlowable(width="60%", thickness=1,
                                color=accent, hAlign='CENTER'))
    elements.append(Spacer(1, 0.5 * cm))
    elements.append(Paragraph(f"por {author}", styles['EbookSubtitle']))

    elements.append(PageBreak())
    return elements
```

---

## Estrutura de Capítulo

```python
def build_chapter(number, title, content_paragraphs, styles, tips=None, summary=None):
    """
    content_paragraphs: lista de strings (cada uma vira um parágrafo)
    tips: lista de strings para caixas de destaque
    summary: lista de strings para resumo do capítulo
    """
    elements = []

    # Número do capítulo
    elements.append(Paragraph(
        f'<font color="#94A3B8">Capítulo {number}</font>',
        ParagraphStyle('ChapNum', fontName='Helvetica', fontSize=10,
                       leading=14, alignment=TA_LEFT, spaceAfter=4)
    ))

    elements.append(Paragraph(title, styles['ChapterTitle']))
    elements.append(HRFlowable(width="30%", thickness=2,
                                color=ACCENT_COLOR, hAlign='LEFT'))
    elements.append(Spacer(1, 0.4 * cm))

    # Parágrafos do conteúdo
    for para in content_paragraphs:
        elements.append(Paragraph(para, styles['BodyText']))

    # Caixas de dica (opcional)
    if tips:
        for tip in tips:
            elements.append(Spacer(1, 0.3 * cm))
            elements.append(Paragraph(f"💡 {tip}", styles['Highlight']))

    # Resumo do capítulo (opcional)
    if summary:
        elements.append(Spacer(1, 0.5 * cm))
        elements.append(Paragraph("📌 O que você aprendeu neste capítulo:", styles['ChapterSummary']))
        for item in summary:
            elements.append(Paragraph(f"• {item}", styles['BulletItem']))

    elements.append(PageBreak())
    return elements
```

---

## Montagem Final do PDF

```python
def generate_ebook(output_path, title, subtitle, author, chapters, accent_hex="#2563EB"):
    """
    chapters: lista de dicts com chaves:
      - number: int
      - title: str
      - content: list[str]  ← parágrafos
      - tips: list[str]     ← opcional
      - summary: list[str]  ← opcional
    """
    template_obj = EbookTemplate(title, author, accent_hex)
    styles = build_styles(accent_hex)

    doc = SimpleDocTemplate(
        output_path,
        pagesize=A4,
        leftMargin=MARGIN,
        rightMargin=MARGIN,
        topMargin=MARGIN + 0.5 * cm,
        bottomMargin=MARGIN,
        title=title,
        author=author,
    )

    story = []

    # Capa
    story += build_cover(title, subtitle, author, accent_hex)

    # Capítulos
    for chap in chapters:
        story += build_chapter(
            number=chap["number"],
            title=chap["title"],
            content_paragraphs=chap["content"],
            styles=styles,
            tips=chap.get("tips"),
            summary=chap.get("summary"),
        )

    doc.build(
        story,
        onFirstPage=template_obj.header_footer,
        onLaterPages=template_obj.header_footer,
    )

    print(f"✅ E-book gerado: {output_path}")
```

---

## Exemplo de Uso Completo

```python
chapters = [
    {
        "number": 1,
        "title": "Por que a IA mudou tudo — e como isso te afeta",
        "content": [
            "Imagine que você tem um assistente disponível 24 horas por dia, 7 dias por semana, "
            "que nunca fica cansado, nunca reclama e está sempre pronto para te ajudar. "
            "Esse assistente existe. Ele se chama Inteligência Artificial.",
            "Mas antes de entrarmos nos detalhes técnicos — e não se preocupe, vamos manter "
            "tudo bem simples — quero te fazer uma pergunta: você já deixou de fazer algo "
            "porque não sabia como começar?",
        ],
        "tips": [
            "Você não precisa ser programador para usar IA. As ferramentas de hoje foram "
            "criadas para qualquer pessoa."
        ],
        "summary": [
            "A IA está acessível para qualquer pessoa com internet",
            "Você não precisa de conhecimento técnico para começar",
            "O momento de aprender é agora",
        ]
    }
]

generate_ebook(
    output_path="/mnt/user-data/outputs/meu-ebook.pdf",
    title="IA para Todos",
    subtitle="Guia Completo para Iniciantes e Intermediários",
    author="Celino",
    chapters=chapters,
    accent_hex="#2563EB"
)
```

---

## Notas Importantes

- **Caracteres especiais em português** (ã, ç, é): Helvetica suporta Latin-1, mas para garantia total registrar fonte `.ttf` (ex: DejaVu, Noto Sans)
- **Imagens**: usar `reportlab.platypus.Image` com caminho absoluto
- **Negrito no texto**: usar tags XML do ReportLab: `<b>texto</b>`
- **Itálico**: `<i>texto</i>`
- **Cor inline**: `<font color="#2563EB">texto</font>`
