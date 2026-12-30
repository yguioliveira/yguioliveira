# Conta Comigo

<img src="../assets/conta-comigo-landing.jpg" width="100%" alt="Conta Comigo home page, in Portuguese.">

An AI financial assistant for Brazilian microentrepreneurs (MEI), built by our team at **Hack Brasil 2026**, where we reached the **in-person final**.

[Open demo](https://conta-comigo-tau.vercel.app) | [Team repository](https://github.com/ArthurSenna25/conta-comigo) | [AI evaluation](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/handoff/avaliacao-ia/CONSOLIDADO-AVALIACAO-IA.md)

## The problem

A microentrepreneur has to record sales and expenses, watch the annual revenue cap and remember the monthly tax, often starting from loose receipts and phone notes.

## The solution

The user types, photographs a receipt, sends a screenshot or records up to 30 seconds of audio. The AI prepares a draft, the person reviews it, and only then is it saved. The dashboard shows the revenue cap, the tax due and alerts, and the chat cites sources when available.

<p align="center"><img src="../assets/fluxo.webp" width="760" alt="Demo simulation in Portuguese: the unsaved AI draft on the left and the confirmed entry on the right."></p>

<sub>Public demo simulation with fictitious data: draft before confirmation and confirmed entry.</sub>

## My part

- **Photo, audio and text input** with Gemini, with draft validation through Zod ([PR #10](https://github.com/ArthurSenna25/conta-comigo/pull/10)).
- **Chat** that combines figures calculated by the system with public references ([PR #26](https://github.com/ArthurSenna25/conta-comigo/pull/26)), plus later fixes to scope and citations.
- **Evaluation of the AI answers** and publication of the evidence ([PR #77](https://github.com/ArthurSenna25/conta-comigo/pull/77)).

## How the AI was evaluated

| Batch | Cases passed | Correct extraction fields |
| --- | --- | --- |
| Chat | 8 of 8 | not applicable |
| Images | 2 of 2 | 28 of 28 |
| Audio | 2 of 2 | 21 of 21 |

These are 12 synthetic cases that check behaviour on those samples. They do not measure overall AI quality or production use. The [full report](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/handoff/avaliacao-ia/CONSOLIDADO-AVALIACAO-IA.md) records method and limits.

## Architecture and engineering

A TypeScript and Next.js web app, with Supabase for authentication, database and storage, and Gemini for the inputs and the chat. Tax calculations live in a deterministic, tested module kept apart from the AI. Details in [ARQUITETURA.md](https://github.com/ArthurSenna25/conta-comigo/blob/main/docs/ARQUITETURA.md).

## Team

| Member | Main responsibility |
| --- | --- |
| Arthur de Senna Nardi Cortina | Home page, interface, data and security |
| Pedro Henrique de Oliveira Frigeri | Signed-in screens, terms and privacy law, knowledge base |
| Murilo Xavier Sarra da Cunha | Tax and financial calculation engine |
| Guilherme Lima de Oliveira | Multimodal input, chat and AI provider |

Arthur maintains the original repository.

[Back to projects](../README.en.md#projects)
