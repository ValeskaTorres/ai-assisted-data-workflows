# Boas Práticas para Fluxos de Dados com IA

**Português** · [English](README.en.md)

Regras e prompts para usar IA generativa (como o Claude) em fluxos de dados de pesquisa,
com uma regra central: **a IA aponta, a pessoa decide**.

## Por que este repositório

Ferramentas de IA conseguem ler planilhas, formulários, e-mails e imagens, e isso acelera muito
a preparação de dados. O risco é a automação alterar a fonte, esconder erros ou expor dados
pessoais. As regras abaixo existem para que a velocidade não custe a confiabilidade.

## Regras de governança

1. **Fonte somente leitura**: planilhas e formulários originais não são alterados. As mudanças
   vão para cópias ou para versões novas (`_v2`, `_v3`).
2. **Humano no circuito**: a IA lista inconsistências e propõe; a gravação só acontece com aprovação.
3. **Rastreabilidade**: cada valor transcrito aponta para a origem (imagem, formulário ou pesquisa).
4. **Sinalizar, não apagar**: linhas com problema recebem status (aberto, esclarecido, aprovado,
   refazer). Nada é excluído em silêncio.
5. **Dados pessoais protegidos**: CPF, telefone e nomes recebem tarja antes de qualquer relatório.
   Exemplo de código: [pii-redaction-ocr](https://github.com/ValeskaTorres/pii-redaction-ocr).
6. **Regras explícitas**: exclusões e desempates (por exemplo, "vale o envio mais recente") ficam
   escritos e são aplicados sempre da mesma forma.

## Padrão de fluxo

```
fonte (somente leitura) ──► IA lê e compara ──► lista de pendências ──► pessoa aprova
                                                                           │
                         cópia ou versão nova ◄── gravação com marcação ◄──┘
```

## Prompts

Versões prontas para adaptar:

| Prompt | Para que serve |
|---|---|
| [Revisão de consistência](prompts/pt/revisao-consistencia.md) | 8 checagens em uma resposta de formulário antes do relatório |
| [Observação neutra](prompts/pt/observacao-neutra.md) | Transformar uma inconsistência em observação de uma linha, sem nomes |
| [Preenchimento com fontes](prompts/pt/preenchimento-fontes.md) | Buscar valores faltantes em fontes ordenadas, com aprovação |

## Ferramentas

Claude (skills, Projetos e conectores) · Google Sheets · Python

## O que aprendi

Aprendi que a IA acelera muito a preparação de dados, mas só é confiável quando existem regras claras sobre o que ela pode e não pode fazer. Manter a fonte somente leitura, exigir aprovação antes de qualquer gravação e registrar a origem de cada valor virou a minha forma de trabalhar com IA. Escrever prompts também é organizar informação: quanto mais explícita a instrução, mais previsível o resultado.
