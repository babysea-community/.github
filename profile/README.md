<div align="center">

<img src="../public/logo.png" width="200" alt="BabySea logo" />

# Unified API for generative media

One API to run AI image and video generation across inference providers. Failover, credit controls, and full observability built in.

<br />

[![BabySea Website](https://custom-icon-badges.demolab.com/badge/visit-website-0D9488?style=for-the-badge&logo=babysea&logoColor=white)](https://babysea.ai)
[![BabySea Docs](https://custom-icon-badges.demolab.com/badge/learn-docs-EA580C?style=for-the-badge&logo=babysea&logoColor=white)](https://babysea.ai/docs)
[![BabySea API](https://custom-icon-badges.demolab.com/badge/explore-api-7C3AED?style=for-the-badge&logo=babysea&logoColor=white)](https://babysea.ai/api-references)
[![BabySea Playground](https://custom-icon-badges.demolab.com/badge/try-playground-2563EB?style=for-the-badge&logo=babysea&logoColor=white)](https://us.babysea.ai/playground)

<br />

<img src="../public/card.png" alt="BabySea card" />

</div>

<br />

## Why BabySea exists

Teams start with direct provider integrations, but differences in schemas, latency, pricing, and delivery behavior create friction over time. BabySea normalizes the execution layer; predictable routing, adaptive provider intelligence, and clear lifecycle visibility. No rebuilding provider operations per integration.

Developers send one typed request and get a consistent lifecycle from request to result, while BabySea handles the provider-facing complexity behind the runtime boundary.

## Runtime map

```mermaid
flowchart LR
  product["Product surfaces<br/>apps, agents, studios"] --> sdk["BabySea SDK<br/>typed generation API"]
  sdk --> control["BabySea runtime<br/>execution control plane"]
  control --> normalize["Normalize<br/>request contracts"]
  control --> route["Route<br/>providers and regions"]
  control --> lifecycle["Observe<br/>state, errors, webhooks"]
  control --> cost["Account<br/>credits and settlement"]
  normalize --> providers["Inference providers<br/>image and video models"]
  route --> providers
  providers --> delivery["Result delivery<br/>files, events, status"]
  lifecycle --> delivery
  cost --> delivery
  delivery --> product

  classDef edge fill:#EEF2FF,stroke:#7C3AED,color:#1E1B4B;
  classDef core fill:#ECFDF5,stroke:#0D9488,color:#064E3B;
  classDef runtime fill:#FEF3C7,stroke:#D97706,color:#78350F;
  classDef output fill:#FCE7F3,stroke:#DB2777,color:#831843;
  class product,sdk edge;
  class control,normalize,route,lifecycle,cost runtime;
  class providers core;
  class delivery output;
```

## What BabySea standardizes

| Layer          | What it standardizes                                                                               | Why it matters                                               |
| :------------- | :------------------------------------------------------------------------------------------------- | :----------------------------------------------------------- |
| **API**        | Create, retrieve, cancel, delete, and observe generations                                          | One contract instead of provider-specific APIs.              |
| **Runtime**    | Provider routing, failover, lifecycle state, errors, and delivery                                  | Workloads stay predictable even when providers differ.       |
| **SDK**        | Typed JavaScript and TypeScript integration via [`babysea`](https://www.npmjs.com/package/babysea) | Clean application boundary. Ships faster.                    |
| **Webhooks**   | Signed generation lifecycle events                                                                 | Downstream systems react reliably to async media jobs.       |
| **Operations** | Regional endpoints, status visibility, trust posture, and failure modes                            | Generative media becomes something teams run, not just call. |

## Open source system

BabySea OSS publishes reusable parts of the execution control plane: the SDK surface, infrastructure primitives, and deployable starters.

```mermaid
flowchart TB
  oss["BabySea OSS"] --> sdk["SDK<br/>typed application boundary"]
  oss --> primitives["Primitives<br/>production infrastructure concerns"]
  oss --> starters["Starters<br/>deployable product surfaces"]

  sdk --> babysea["babysea<br/>TypeScript SDK"]
  sdk --> semantic["semantic-lady<br/>schema unification SDK"]

  primitives --> adaptive["Adaptive Island<br/>provider selection"]
  primitives --> ledger["Ledger Fortress<br/>credit settlement"]
  primitives --> rosetta["Rosetta Bridge<br/>request normalization"]

  starters --> media["Generative Media Starter<br/>credit-based media app"]
  starters --> sherin["Sherin<br/>private self-hosted workspace"]
  starters --> babychain["BabyChain<br/>model chain API engine"]
  starters --> gallery["Image Gallery<br/>generative art showcase"]

  classDef root fill:#111827,stroke:#111827,color:#FFFFFF;
  classDef sdkClass fill:#F3E8FF,stroke:#7C3AED,color:#3B0764;
  classDef primitiveClass fill:#FFF7ED,stroke:#EA580C,color:#7C2D12;
  classDef starterClass fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
  class oss root;
  class sdk,babysea,semantic sdkClass;
  class primitives,adaptive,ledger,rosetta primitiveClass;
  class starters,media,sherin,babychain,gallery starterClass;
```

## BabySea OSS taxonomy

BabySea open source projects are organized into three categories:

| Category      | Description                                                                                                                                                                                                       |
| :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SDK**       | Typed developer entry points for creating, tracking, and managing BabySea workloads from application code.                                                                                                        |
| **Primitive** | Reusable infrastructure boundaries extracted from BabySea's execution control plane. Each primitive focuses on one system concern.                                                                                |
| **Starter**   | Deployable reference applications that combine product UI, auth, storage, and BabySea execution patterns. Some starters include billing. Sherin variants ship model-specific configurations (FLUX, Qwen, Runway). |

## Portfolio

### SDKs

| Project                                                      | Status     | Boundary                                                |
| :----------------------------------------------------------- | :--------- | :------------------------------------------------------ |
| [BabySea SDK](https://www.npmjs.com/package/babysea)         | Production | Execution control plane SDK for generative media.       |
| [Semantic Lady](https://www.npmjs.com/package/semantic-lady) | Production | Schema unification SDK for generative media model APIs. |

### Primitives

| Project                                                                 | Status     | Boundary                                                                      |
| :---------------------------------------------------------------------- | :--------- | :---------------------------------------------------------------------------- |
| [Adaptive Island](https://github.com/babysea-community/adaptive-island) | Production | Cache-first provider selection engine for multi-provider inference workloads. |
| [Ledger Fortress](https://github.com/babysea-community/ledger-fortress) | Production | Atomic credit settlement engine for async inference workloads.                |
| [Rosetta Bridge](https://github.com/babysea-community/rosetta-bridge)   | Production | Request normalization engine for multi-provider inference workloads.          |

### Starters

| Project                                                                                   | Status     | Boundary                                                                           |
| :---------------------------------------------------------------------------------------- | :--------- | :--------------------------------------------------------------------------------- |
| [BabyChain](https://github.com/babysea-community/babychain)                               | Production | Canvas studio and durable chain API for image and video model workflows.           |
| [Blazer](https://github.com/babysea-community/blazer)                                     | Production | AI starter-pack powered by Backblaze B2, Genblaze SDK, and GMI Cloud.              |
| [Generative Media Starter](https://github.com/babysea-community/generative-media-starter) | Working    | Credit-based generative media app with auth, prepaid credits, and private storage. |
| [Image Gallery Starter](https://github.com/babysea-community/image-gallery-starter)       | Production | Deployable gallery for showcasing generative artworks.                             |
| [Sherin](https://github.com/babysea-community/sherin)                                     | Production | Private workspace for generative media with own key, domain, and storage.          |
| [Sherin for FLUX](https://github.com/babysea-community/sherin-for-flux)                   | Production | Private workspace for generative media, powered by FLUX models.                    |
| [Sherin for Qwen](https://github.com/babysea-community/sherin-for-qwen)                   | Production | Private workspace for generative media, powered by Qwen models.                    |
| [Sherin for Runway](https://github.com/babysea-community/sherin-for-runway)               | Production | Private workspace for generative media, powered by Runway models.                  |

## Quickstart

Install the TypeScript SDK:

```bash
npm install babysea
```

Keep write-capable API keys server-side.

Create a generation:

```ts
import { BabySea } from 'babysea';

const client = new BabySea({
  apiKey: process.env.BABYSEA_API_KEY!,
  region: 'us',
});

const generation = await client.generate('bfl/flux-schnell', {
  generation_prompt:
    'A cinematic studio product shot of a ceramic espresso cup',
  generation_provider_order: 'fastest',
});

console.log(generation.data.generation_id);
```

Wait for the result:

```ts
const completed = await client.waitForGeneration(
  generation.data.generation_id,
  { timeout: 120_000, interval: 2_000 },
);

console.log(completed.data.generation_status);
console.log(completed.data.generation_output_file);
```

Full guide: [docs.babysea.ai/quickstart](https://docs.babysea.ai/quickstart)

## Built for builders who need more than a model call

| Need                             | How BabySea helps                                                               |
| :------------------------------- | :------------------------------------------------------------------------------ |
| Ship generation features quickly | Typed SDK, playground, generated cURL, and reference starters.                  |
| Avoid provider lock-in           | Public request contracts and provider-aware execution boundaries.               |
| Run async media safely           | Lifecycle states, signed webhooks, structured errors, and cancellation.         |
| Control cost and reliability     | Provider ordering, routing intelligence, failover, and credit-aware primitives. |
| Operate globally                 | Regional APIs for US, EU, and JP workloads.                                     |

## Regions

| Region | Playground                                                           | API                            |
| :----- | :------------------------------------------------------------------- | :----------------------------- |
| US     | [https://us.babysea.ai/playground](https://us.babysea.ai/playground) | `https://api.us.babysea.ai/v1` |
| EU     | [https://eu.babysea.ai/playground](https://eu.babysea.ai/playground) | `https://api.eu.babysea.ai/v1` |
| JP     | [https://jp.babysea.ai/playground](https://jp.babysea.ai/playground) | `https://api.jp.babysea.ai/v1` |

Choose the region closest to your users, compliance needs, or provider availability.

## Trust and operations

BabySea runs production generative media workloads. Regional endpoints, API key authentication, structured errors, signed webhooks, rate limits, status visibility, and a trust center are built in.

| Surface       | Link                                                         |
| :------------ | :----------------------------------------------------------- |
| Trust Center  | [trust.babysea.ai](https://trust.babysea.ai)                 |
| Status        | [status.babysea.ai](https://status.babysea.ai)               |
| Documentation | [docs.babysea.ai](https://babysea.ai/docs)                   |
| Playground    | [us.babysea.ai/playground](https://us.babysea.ai/playground) |
| npm           | [babysea](https://www.npmjs.com/package/babysea)             |
