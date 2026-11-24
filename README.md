# 🎰 Slot Machine

Simulador de uma máquina caça-níqueis desenvolvido com React e ASP.NET Core, utilizando RPC (Remote Procedure Call) por meio do SignalR para comunicação em tempo real entre cliente e servidor.

O projeto explora conceitos de sistemas distribuídos, gerenciamento de sessões, controle de concorrência e separação entre interface e regras de negócio.

## 🚀 Demonstração

[**Acessar aplicação — Deploy na Vercel**](https://slot-machine-client-eosin.vercel.app/)

## Tecnologias utilizadas

**Front-end**
- React
- TypeScript
- Tailwind CSS
- Vite
- SignalR Client

**Back-end**
- C#
- .NET 10
- ASP.NET Core
- SignalR
- Docker

## Funcionalidades

- Comunicação cliente-servidor em tempo real.
- Animação dos rolos e interface responsiva.
- Gerenciamento individual de sessões e saldos virtuais.
- Geração aleatória de resultados (RNG) no servidor.
- Validação de apostas e cálculo de premiações no back-end.
- Controle de concorrência com `ConcurrentDictionary` e `lock`.

## Arquitetura

O projeto é dividido em duas aplicações independentes:

- `client/` — Interface, animações, gerenciamento de estado e comunicação com o servidor.
- `server/` — Motor do jogo, gerenciamento de sessões, geração de resultados e regras de negócio.

O cliente realiza chamadas remotas ao servidor através do SignalR Hub, mantendo o processamento das jogadas e a atualização dos saldos sob responsabilidade do back-end.

## Executando localmente

Clone o repositório:

```bash
git clone https://github.com/yurimartins01/slot-machine.git
cd slot-machine
```

**Back-end** — Requer .NET 10 SDK:

```bash
cd server/SlotMachine.Server
dotnet run
```

**Front-end** — Em outro terminal, a partir da raiz do repositório, requer Node.js:

```bash
cd client
npm install
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`.

---

Projeto desenvolvido para fins educacionais e demonstração de conceitos de engenharia de software, sem utilização de dinheiro real.
