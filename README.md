# Daniel Neris

**Senior Backend Engineer** · Node.js, TypeScript · Distributed Systems & P2P · Fintech & Web3

I build production backends in Node.js and TypeScript for fintech, banking and Web3. I co-founded Zuvia, the platform behind Brazil's first real estate tokenization on B3 infrastructure, with R$300M+ in transaction volume and 8,000+ investors. Now I'm focused on privacy-first, decentralized, peer-to-peer software on the Holepunch/Pear stack, which I build under [Ciranda](https://ciranda.dev).

Dubai, UAE · [danielneris.dev](https://danielneris.dev) · [LinkedIn](https://www.linkedin.com/in/danielneris) · [CV](https://danielneris.dev/daniel-neris-cv.pdf)

## Building

Three products at [Ciranda](https://ciranda.dev), all in beta:

- **[Kolo](https://kolo.ciranda.dev)** (beta): a peer-to-peer stack in Go. Peers find each other through a DHT, connect directly over an encrypted channel and keep a signed log, with no server in between. Optional relay and bootstrap node that you run yourself.
- **[Capy](https://capy.ciranda.dev)** (beta): private meeting rooms that replicate directly between participants on Pear. Voice and video calls, chat and files, then a speaker-labelled transcript, minutes and speaking insights written by on-device AI (QVAC). No accounts, and no server can read a room. For macOS, Windows and Linux.
- **[Myna](https://myna.ciranda.dev)** (beta): a desktop app in Go that posts one video to YouTube, TikTok, Instagram, Facebook, LinkedIn, Bluesky and X, each account at its own time. Devices sync peer to peer over Kolo, and an MCP server lets AI agents do the posting. Open source (AGPL-3.0).

## Open source

- **[retry](https://github.com/DanielNeris/retry)**: asynchronous interviews that run peer-to-peer on Pear. Blind-pairing invites, one Hyperdrive per side, on-device transcription and answer review. No server, no API calls.
- **[udp-from-scratch](https://github.com/DanielNeris/udp-from-scratch)**: reliable transport over raw UDP in Node.js with zero dependencies. Binary wire format, acknowledgements, retransmission and an anti-spoofing handshake.
- **[event-driven-ecommerce-system](https://github.com/DanielNeris/event-driven-ecommerce-system)**: NestJS microservices over Kafka with a transactional outbox, saga with compensation, Redis distributed locks, dead-letter queues and a CQRS read model.

## Experience

- **Founder & Software Engineer**, [Ciranda](https://ciranda.dev) (2026 to now): Kolo, Capy and Myna, peer-to-peer software in Go and on Pear, all in beta.
- **Senior Software Engineer**, Nova Information Technology, Dubai (2025 to now): KYC and compliance APIs in Node.js and TypeScript behind 20K+ identity verifications.
- **Principal Software Engineer & Co-founder**, Zuvia (2022 to 2025): tokenization platform built on event-driven microservices, PostgreSQL, Solidity contracts and multisig wallets.
- **Senior Software Engineer (Contract)**, SHSquads (2024 to 2025): backend systems for 5 fintech clients, products with 100K+ users.
- **Lead Software Engineer & Co-founder**, SkyDan (2021 to 2022): Web3 and backend architecture for NFT and betting dApps.
- **Software Engineer**, Live On Solutions (2019 to 2021): Banking-as-a-Service, lending and digital wallets. Cut API latency by 40%.

## Stack

- **Architecture:** system design, domain-driven design, microservices, event-driven architecture, event sourcing, CQRS
- **Backend:** Node.js, TypeScript, Go, NestJS, Express
- **Distributed systems:** transactional outbox, saga, idempotency, circuit breakers, retries with backoff, dead-letter queues, rate limiting
- **P2P:** Holepunch/Pear, Bare, Hypercore, Hyperdrive, Hyperbee, Autobase, Hyperswarm, Protomux, QVAC, UDP
- **Data & messaging:** PostgreSQL, Kafka, BullMQ, Redis, MongoDB, OpenSearch
- **Cloud:** AWS (EC2, S3, Lambda, ECS, SQS, SNS, EventBridge, API Gateway, IAM, VPC), serverless, Docker, CI/CD
- **Security:** OAuth2, JWT
- **Fintech & Web3:** tokenization, Solidity, smart contracts, multisig wallets, Banking-as-a-Service
