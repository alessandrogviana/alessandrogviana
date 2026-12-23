<img src="assets/banner.png" alt="Alessandro Gomes Viana, AI Engineer: sistemas multiagentes, RAG e automação" width="100%">

Construo sistemas de IA que rodam todos os dias em uma empresa real: agentes que atendem clientes, busca que cita as fontes e automações que sabem a hora de parar e chamar uma pessoa.

Fundador da [Infinity Intelligence](https://infinityintelligence.com.br). Moro em Curitiba. Aberto a vagas e projetos remotos, inclusive em horário dos EUA.

**[LinkedIn](https://www.linkedin.com/in/alessandro-gomes-viana)** · **[Site](https://infinityintelligence.com.br)** · [English](README.md)

## Sistemas que mantenho

**Conversas com clientes por multiagentes**<br>
Os agentes leem o histórico e as regras do negócio e redigem a resposta. O código confere antes do envio.<br>
*Resultado: o modelo reserva fica a cerca de 1 ponto do principal na avaliação.*

**Operação de agentes com Hermes**<br>
Estendi o [Hermes Agent](https://github.com/NousResearch/hermes-agent), projeto de código aberto da Nous Research, com serviços em Python e Node.js: rotinas agendadas, histórico de conversas, leitura de áudio e imagem e travas de envio.<br>
*Resultado: os serviços voltam sozinhos depois de uma falha, e o envio automático é bloqueado quando não há modelo aprovado disponível.*

**Assistente de conhecimento (RAG)**<br>
Busca híbrida em pgvector. Toda resposta cita a fonte, e o código rejeita citações que não existem.<br>
*Resultado: mais de 90% de acerto na avaliação.*

**CRM e fila de tarefas**<br>
Next.js, TypeScript e PostgreSQL, com serviços em Python que coletam e enriquecem dados.<br>
*Resultado: custo de IA por lead qualificado reduzido em mais da metade.*

**Produção de sites**<br>
Skills reutilizáveis do Claude Code, com verificação automática de desempenho e qualidade antes de publicar.<br>
*Resultado: mais de 190 sites publicados.*

### Por dentro do sistema de conversas

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/system-mobile-dark.png">
  <source media="(max-width: 600px)" srcset="assets/system-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.png">
  <img src="assets/system-light.png" alt="A mensagem chega, o contexto é carregado, o modelo principal redige a resposta com um modelo reserva disponível, o código confere e a resposta é enviada ou passa para uma pessoa. Tudo fica registrado no CRM." width="100%">
</picture>

O código é privado porque sustenta uma operação real. Posso apresentar a arquitetura e as decisões técnicas em uma reunião.

## Também em construção

**Dozen, aplicativo de planejamento com IA**<br>
Next.js e Supabase, com regras de acesso por linha, tarefas de IA em segundo plano, limite de tokens por usuário e teto mensal de gasto com IA.<br>
*Situação: pré-lançamento, validado em ambiente de testes.*

**Kaidrel's Journey, RPG 2D**<br>
Phaser, TypeScript e PostgreSQL, com testes automatizados de missões, mapas e batalhas.<br>
*Situação: em desenvolvimento, roda localmente.*

## Stack

- **IA:** APIs da Claude, Gemini e OpenAI, agentes, RAG, avaliação, Hermes Agent, Claude Code
- **Backend:** Python, FastAPI, Node.js, TypeScript, PostgreSQL, pgvector, Supabase
- **Frontend:** React, Next.js
- **Automação:** n8n, webhooks, filas de tarefas
- **Qualidade e entrega:** Vitest, Playwright, Docker, Linux, Vercel

## Trajetória

Programo desde 2009, em telecom, educação e e-commerce, incluindo gestão de TI. Já trabalhei com PHP, C#/.NET, Oracle e MySQL, o que ajuda a conectar novos sistemas de IA ao software que a empresa já usa.
