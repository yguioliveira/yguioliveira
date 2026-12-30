# Conta Comigo

<img src="../assets/conta-comigo-landing.jpg" width="100%" alt="Página inicial do Conta Comigo.">

Assistente financeiro com IA para microempreendedores individuais (MEI), desenvolvido em equipe no **Hack Brasil 2026**, em que chegamos à **final presencial**.

[Abrir demo](https://conta-comigo-tau.vercel.app) | [Código da equipe](https://github.com/ArthurSenna25/conta-comigo) | [Avaliação da IA](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/handoff/avaliacao-ia/CONSOLIDADO-AVALIACAO-IA.md)

## O problema

O MEI precisa registrar vendas e despesas, acompanhar o limite anual e lembrar do DAS, muitas vezes a partir de comprovantes soltos e anotações no celular.

## A solução

O usuário escreve, fotografa um comprovante, manda um print ou grava um áudio de até 30 segundos. A IA monta um rascunho, a pessoa confere e só então o lançamento é salvo. O painel mostra o limite do MEI, o DAS e alertas, e o chat cita as fontes quando disponíveis.

<p align="center"><img src="../assets/fluxo.webp" width="760" alt="Simulação da demo: à esquerda, o rascunho criado pela IA e ainda não salvo; à direita, o lançamento confirmado."></p>

<sub>Simulação pública da demo, com dados fictícios: rascunho antes da confirmação e lançamento confirmado.</sub>

## Minha contribuição

- **Entrada por foto, áudio e texto** com Gemini, com validação do rascunho por Zod ([PR #10](https://github.com/ArthurSenna25/conta-comigo/pull/10)).
- **Chat** que combina os valores calculados pelo sistema com referências públicas sobre o MEI ([PR #26](https://github.com/ArthurSenna25/conta-comigo/pull/26)) e correções posteriores de escopo e fontes.
- **Avaliação das respostas da IA** e publicação das evidências ([PR #77](https://github.com/ArthurSenna25/conta-comigo/pull/77)).

## Como a IA foi avaliada

| Lote | Casos aprovados | Campos de extração corretos |
| --- | --- | --- |
| Chat | 8 de 8 | não se aplica |
| Imagens | 2 de 2 | 28 de 28 |
| Áudios | 2 de 2 | 21 de 21 |

São 12 casos sintéticos, úteis para verificar o comportamento nessas amostras. Não medem a qualidade geral da IA nem o uso em produção. O [relatório completo](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/handoff/avaliacao-ia/CONSOLIDADO-AVALIACAO-IA.md) registra método e limites.

## Arquitetura e engenharia

Aplicação web em TypeScript e Next.js, com Supabase para autenticação, banco e armazenamento, e Gemini para as entradas e o chat. Os cálculos fiscais ficam em um módulo determinístico e testado, separado da IA. Detalhes em [ARQUITETURA.md](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/ARQUITETURA.md).

## Equipe

| Integrante | Principal responsabilidade |
| --- | --- |
| Arthur de Senna Nardi Cortina | Página inicial, interface, dados e segurança |
| Pedro Henrique de Oliveira Frigeri | Telas autenticadas, termos e LGPD, base de conhecimento |
| Murilo Xavier Sarra da Cunha | Motor de cálculo fiscal e financeiro |
| Guilherme Lima de Oliveira | Ingestão multimodal, chat e provedor de IA |

O repositório original é mantido pelo Arthur.

[Voltar aos projetos](../README.md#projetos)
