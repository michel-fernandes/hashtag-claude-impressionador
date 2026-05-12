---
name: doc-transformer
description: "Transforma qualquer documento enviado (PDF, DOCX, TXT, imagem, CSV) em um formato de saída profissional escolhido pelo usuário. Use esta skill SEMPRE que o usuário enviar um arquivo e pedir para transformar, converter, resumir, reescrever, extrair ações, criar apresentação a partir de, gerar e-mail baseado em, fazer post sobre, ou qualquer variação de transformação de conteúdo. Trigger obrigatório mesmo com frases vagas como 'transforma isso', 'faz um resumo', 'preciso mandar um email sobre isso', 'monta uns slides com isso', 'posta isso no LinkedIn', 'quais as ações desse doc?', 'me dá o principal desse arquivo'. NÃO usar para edição do próprio arquivo (ex: corrigir formatação de um DOCX) — apenas para transformação do conteúdo em novo formato."
---

# Doc Transformer

Lê qualquer documento e transforma seu conteúdo em um dos 5 formatos de saída.

## Formatos de saída disponíveis

| # | Formato | Output |
|---|---------|--------|
| 1 | Resumo Executivo | PDF |
| 2 | Lista de Ações | Markdown (.md) |
| 3 | Rascunho de E-mail | Texto inline |
| 4 | Outline para Slides | Markdown (.md) |
| 5 | Post para Redes Sociais | Texto inline |

## Etapa 0 — Ler o arquivo

1. Verificar a pasta `arquivos-testes/` do projeto para localizar o arquivo
2. Identificar a extensão e aplicar a estratégia correta:
   - `.pdf` → extrair texto com ferramenta adequada (pdftotext, pypdf)
   - `.docx` → usar pandoc para extrair texto
   - `.txt`, `.md`, `.csv` → ler direto (verificar tamanho antes)
   - imagem → transcrever o texto visível
3. Se o conteúdo já estiver no contexto (colado no chat), usar diretamente — não acessar o disco

## Etapa 1 — Identificar o formato desejado

Se o usuário já indicou o formato (ex: "faz um email sobre isso"), ir direto para Etapa 2.

Se não indicou, perguntar usando a tabela de formatos acima. Pergunta única, sem explicações extras.

## Etapa 2 — Processar e gerar output

### Formato 1: Resumo Executivo (PDF)

Gerar um PDF formatado com a seguinte estrutura fixa:
```
RESUMO EXECUTIVO
[Título derivado do documento]
Data: [data atual]

CONTEXTO
[2-3 frases: do que trata o documento, quem é o público]

PONTOS-CHAVE
• [ponto 1 — frase completa, não fragmento]
• [ponto 2]
• [máximo 7 pontos]

CONCLUSÃO
[1 parágrafo: síntese do que foi apresentado]

PRÓXIMOS PASSOS
□ [ação concreta 1]
□ [ação concreta 2]
□ [máximo 5 ações]
```

### Formato 2: Lista de Ações (Markdown)

Extrair do documento toda frase que implique ação (verbos no imperativo, infinitivo, ou compromissos futuros).

Estrutura do output:
```markdown
# Ações extraídas de: [nome do arquivo]

## Prioridade Alta
- [ ] [ação] — *contexto de onde foi extraída*

## Prioridade Média
- [ ] [ação] — *contexto*

## Prioridade Baixa
- [ ] [ação] — *contexto*

## Prazos mencionados
| Ação | Prazo | Status |
|------|-------|--------|
```

Critério de prioridade: prazos curtos ou linguagem urgente = alta. Menções genéricas sem prazo = baixa.

### Formato 3: Rascunho de E-mail

Gerar inline no chat (não criar arquivo). Regras:
- Identificar destinatário implícito pelo conteúdo (ex: ata de reunião → participantes; relatório → gestor)
- Tom profissional e direto
- Estrutura: saudação + contexto em 1 frase + corpo em 2 parágrafos máximo + call-to-action + despedida
- Máximo 150 palavras
- Incluir sugestão de assunto do e-mail

### Formato 4: Outline para Slides

Estrutura do output Markdown:
```markdown
# [Título da Apresentação]

## Slide 1 — [Título do slide]
- Ponto principal
- Detalhe de suporte
- Dado ou exemplo
> Nota do apresentador: [o que falar nesse slide]

## Slide 2 — [Título]
...
```

Regras:
- 1 slide = 1 ideia principal
- Máximo 4 bullets por slide
- Mínimo 5, máximo 12 slides
- Sempre incluir: slide de abertura, slide de agenda, slides de conteúdo, slide de próximos passos, slide de encerramento

### Formato 5: Post para Redes Sociais

Gerar inline no chat (não criar arquivo). Produzir 2 versões:

**Versão Twitter/X** (máximo 280 caracteres):
- Gancho forte na primeira frase
- 1-2 hashtags relevantes

**Versão LinkedIn** (máximo 200 palavras):
- Hook na primeira linha (separada por quebra de linha)
- 3 parágrafos curtos
- Fechamento com pergunta ou call-to-action
- 3-5 hashtags

## Etapa 3 — Entregar o output

- Formatos 1, 2, 4: salvar arquivo na pasta `resultados/` do projeto
- Formatos 3, 5: exibir inline no chat (não criar arquivo)
- Após entregar, perguntar: "Quer que eu transforme esse mesmo conteúdo em outro formato?"

## Exemplos de input → output

**Input:** Ata de reunião de sprint (PDF)
**Formato 2 → Lista de Ações:**
```
## Prioridade Alta
- [ ] Corrigir bug de login no app mobile — *mencionado por Carlos, prazo sexta*
- [ ] Enviar proposta comercial para cliente X — *decisão da reunião, prazo 48h*
```

**Input:** Artigo técnico sobre IA (TXT)
**Formato 5 → Post LinkedIn:**
```
A maioria das empresas está usando IA errado.

Não é sobre substituir pessoas. É sobre eliminar o trabalho
que ninguém deveria estar fazendo manualmente.

3 sinais de que sua empresa está pronta para IA aplicada:
→ Processos repetitivos que consomem +2h/dia
→ Dados em planilhas que ninguém analisa
→ Equipe sobrecarregada com tarefas operacionais

Qual desses sinais você reconhece na sua empresa?

#IA #Produtividade #Automação
```
