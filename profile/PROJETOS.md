# Projetos

[← Voltar ao perfil](https://github.com/willdeschepper)

**IA e plataformas:** [MuAiFlow](#muaiflow) · [AI Medical Review](#ai-medical-review) · [CreatorOps](#creatorops) · [TeamSync](#teamsync)<br>
**Apps mobile:** [MemoriaViva](#memoriaviva) · [Protocolo da Dor](#protocolo-da-dor) · [Tarja Rosa](#tarja-rosa) · [HER2 e Lanxess](#her2-e-lanxess)<br>
**Projetos públicos em React Native:** [Plan & Eat Delivery](#plan--eat-delivery) · [Event Check-in](#event-check-in) · [Food Delivery](#food-delivery) · [Appointment Book](#appointment-book)<br>
**Mais:** [Sites](#sites) · [Arquivo histórico](#arquivo-histórico)

---

## IA e plataformas

### MuAiFlow

Framework open source de orquestração multi-agente, publicado no npm.

Um agente planeja, um **segundo agente** revisa o plano, o humano aprova, e só então a execução acontece. A aprovação humana é garantida pela arquitetura, não por convenção: nenhum agente consegue marcar um plano como aprovado.

CLI própria, extensão para VS Code, sistema de skills instaláveis e roteamento por tier de modelo. Agnóstico de fornecedor, funciona com Claude Code, Codex CLI e outros agentes.

`TypeScript` `Node.js` `CLI` `VS Code Extension` `MIT`

**[Ver repositório →](https://github.com/willdeschepper/MuAiFlow)**

### AI Medical Review

Agente de pré-triagem clínica pelo Protocolo de Manchester. Construído para o Global AI Hackathon (Qwen Cloud, Track 4).

O foco não foi "integrar um LLM". Foi construir mecanismos de controle para AI em um contexto clínico. Arquitetura anti-alucinação em cinco camadas, incluindo um **validador determinístico que sobrepõe a decisão da AI** em casos críticos, com trilha de auditoria em banco.

Servidor MCP como host canônico das ferramentas clínicas. Decisão registrada em ADR: sem RAG vetorial, conhecimento crítico vira código auditável em vez de memória de modelo.

`TypeScript` `NestJS` `React` `MCP` `Function Calling` `Drizzle` `PostgreSQL` `MIT`

**[Ver repositório →](https://github.com/willdeschepper/ai-medical-review)**

### CreatorOps

Plataforma local em Python para programas de creators e afiliados, com atribuição de vendas, comissões, payouts idempotentes e reconciliação agentic com gates determinísticos.

### TeamSync

Plataforma de gestão de squads, construída do zero e em produção.

Monorepo com três aplicações consumindo uma única API em arquitetura de camadas: web em React 19, API em Express 5 e cliente desktop em Tauri com Rust. RBAC sempre revalidado no backend, autenticação corporativa via Microsoft Entra ID, webhooks do GitHub com validação de assinatura sobre o corpo cru, jobs agendados e graceful shutdown.

Testes em três níveis, com validação automatizada no build.

`React 19` `Express 5` `PostgreSQL` `Drizzle` `Tauri` `Rust` `Playwright`

---

## Apps mobile

### MemoriaViva

*Programa Alzheimer, Libbs*

Aplicativo **React Native para iOS e Android** desenvolvido para apoiar cuidadores de pacientes com Alzheimer, integrado a um backend Node.js e a um portal utilizado por profissionais de saúde.

Atuei de ponta a ponta, da arquitetura ao desenvolvimento e à publicação nas duas lojas. O aplicativo permite registrar medicamentos, sinais vitais, quedas e outros eventos mesmo sem conexão: os dados são persistidos localmente e sincronizados em lote com o backend quando a rede retorna.

O produto começou com um MVP controlado de 10 pacientes e 10 enfermeiros e evoluiu por meio de rollout progressivo. O principal desafio de engenharia foi manter a continuidade dos registros no dia a dia do cuidado, inclusive em cenários de conectividade instável.

**Stack original:** `React Native` `React Navigation` `Redux/Redux-Saga` `AsyncStorage` `Node.js` `REST APIs` `Jest`

O aplicativo original não está mais disponível nas lojas. Para apresentar suas telas e fluxos, disponibilizo uma demonstração interativa por meio de um protótipo navegável.

**[Ver demonstração interativa →](https://native-apps-three.vercel.app/memoria-viva/)**

### Protocolo da Dor

*Apoio à avaliação de fibromialgia*

Aplicativo de apoio a profissionais de saúde na avaliação e abordagem da fibromialgia. A interface reúne um mapa corporal interativo para seleção das áreas dolorosas e apresenta o Índice de Dor Generalizada (IDG), a Escala de Gravidade dos Sintomas (EGS) e a distribuição da dor por regiões.

O fluxo organiza os parâmetros informados e apresenta uma classificação como apoio complementar ao raciocínio clínico. Também reúne seções de abordagem sistêmica, encaminhamento à psiquiatria, terapêutica e referências bibliográficas.

**Stack original:** `React Native` `React Navigation` `Node.js` `REST APIs` `Jest`

**[Ver demonstração interativa →](https://native-apps-three.vercel.app/protocolo-da-dor/)**

### Tarja Rosa

*Saúde feminina, autocuidado e lembretes via WhatsApp*

Aplicativo de saúde e bem-estar feminino para a Libbs, reunindo conteúdo educativo, autocuidado e apoio à rotina de medicamentos em uma experiência mobile com temas claro e escuro.

O **TarjaBot** permite configurar lembretes de tomada de medicamentos pelo WhatsApp e registrar as confirmações da usuária. Um painel apresenta os indicadores de mensagens enviadas, recebidas e confirmadas, com consulta por período.

A experiência inclui **podcasts**, dicas e notícias sobre sexualidade, contracepção e atualidades, além de conteúdos de alimentação, exercícios, alongamento, meditação e yoga. Os conteúdos são organizados por categorias, com recursos de busca, curtidas e favoritos.

O **TarjaMoji** acrescenta uma camada de personalização: a usuária monta seu avatar escolhendo cabelo, cor, tom de pele e outros traços, com figurinhas que também aparecem nas conversas do TarjaBot.

**Stack original:** `React Native` `React Navigation` `Node.js` `REST APIs` `Jest`

**Recursos e integrações:** `WhatsApp` `Lembretes agendados` `Podcasts` `Visualização de dados` `Temas claro/escuro` `Avatares personalizáveis`

O aplicativo original não está mais disponível nas lojas. A demonstração interativa preserva suas interfaces e fluxos para apresentação do projeto.

**[Ver demonstração interativa →](https://native-apps-three.vercel.app/tarja-rosa/)**

### HER2 e Lanxess

Também publicados nas lojas e hoje fora do ar, com demonstração web.

- [HER2](https://native-apps-three.vercel.app/her2/): interface interativa com seleção de características de perfis clínicos
- [Lanxess](https://native-apps-three.vercel.app/lanxess/): demonstração interativa

---

## Projetos públicos em React Native

Projetos públicos que conectam experiência mobile, operação offline e confiabilidade de workflows.

### Plan & Eat Delivery

Aplicativo para entregadores com autenticação, atribuição de entregas, mapas e conclusão de pedidos. A conclusão persiste o comando antes do envio, reutiliza uma `Idempotency-Key` em novas tentativas e retoma a sincronização após perda de conexão ou resposta incerta.

`React Native` `Expo Router` `TanStack Query` `MMKV` `Keychain` `NetInfo`

**[Ver repositório →](https://github.com/willdeschepper/plan-and-eat-delivery)**

### Event Check-in

Aplicativo de check-in em eventos com QR Code e código manual. Cada operação é persistida em SQLite antes da chamada de rede, com prevenção de duplicidade, backoff, reconciliação e cenário de carga em k6.

`React Native` `Expo Router` `SQLite` `SecureStore` `NetInfo` `k6`

**[Ver repositório →](https://github.com/willdeschepper/event-checkin)**

### Food Delivery

Jornada mobile de delivery com cardápio, carrinho, checkout e acompanhamento de pedido. Pedidos criados sem conexão permanecem pendentes no aparelho e são sincronizados preservando a identidade idempotente.

`React Native` `Expo Router` `TanStack Query` `Zustand` `SQLite` `Vitest`

**[Ver repositório →](https://github.com/willdeschepper/food-delivery)**

### Appointment Book

Componente reutilizável de agenda diária para React Native, com timeline de 24 horas, eventos sobrepostos, formatos 12/24h e layout responsivo. Publica builds CJS/ESM com declarações TypeScript e testes automatizados.

`React Native` `TypeScript` `tsup` `Vitest`

**[Ver repositório →](https://github.com/willdeschepper/appointment-book)**

---

## Sites

**React / Next.js**

- [Three4 Academy](https://three4-front.vercel.app/)
- [Masterclass Digital Design](https://masterclassdigitaldesign.vercel.app/)
- [Blathy](https://blathy.vercel.app/)
- [Luz](https://luz-nextjs.vercel.app/)
- [Mumu Generator](https://mumu-generator.vercel.app/)

**Vue**

- [4RWeb](https://www.4rweb.net)

## Arquivo histórico

<details>
<summary>Flash, jQuery e projetos antigos</summary>

<br>

Projetos de fases anteriores da carreira, mantidos como registro. Alguns rodam hoje via Ruffle.

- [Ability](https://ability-game-flash.vercel.app/): jogo de plataforma que criei em ActionScript
- [Cinamaker](https://cinamaker.vercel.app/)
- [Flash Sites](https://flashsites-eight.vercel.app/)
- [Programa Viva](https://www.programaviva.com.br/)
- [Receita de Vida](https://receitadevida.com.br/)
- [Grupo Almah](https://www.grupoalmah.com.br)
- [Fibromialgia Diagnóstico](https://fibromialgiadiagnostico.com.br/): Angular

</details>
