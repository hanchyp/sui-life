<div align="center">

<img src="docs/images/banner.png" width="100%" alt="SuiLife: real-life quests, on-chain rewards" />

# SuiLife

### Real-life quests, on-chain rewards

A quest board on the Sui blockchain. Organisers post a real-world activity, such as a fun run, a beach cleanup or a meetup, and lock a SUI prize in a vault. Participants join, upload proof that they showed up, get verified by the organiser, and claim their share of the prize.

![Sui](https://img.shields.io/badge/Sui_Testnet-4DA2FF?style=flat-square&logo=sui&logoColor=white)
![Move](https://img.shields.io/badge/Move-1E1E1E?style=flat-square&logoColor=white)
![React](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript_5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=flat-square&logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)

[Live demo](https://sui-life.vercel.app) · [How it works](#-how-a-quest-works) · [Features](#-key-features) · [Run it locally](#-running-locally)

</div>

> [!TIP]
> Open the live demo with a Sui wallet set to **Testnet** (for example Slush). Get test SUI from the faucet, swap a little for **LIFE** under *Buy LIFE*, and you can post your first quest.

> [!NOTE]
> The quests in the screenshots are sample data from a local build. The live board starts empty until someone creates a quest.

---

## 🧩 Problem

- **Community events struggle with turnout**: people sign up, then don't come.
- **Rewards are handed out by hand**: prize money moves through bank transfers and spreadsheets, with no public record.
- **Participants have to trust the organiser** to actually pay.

## 💡 Solution

SuiLife locks the prize **on-chain before the quest starts**, so participants can see the money is there. Payout happens through the contract once the organiser approves the proof.

<div align="center">

| 🏁 **Create** | 📸 **Prove** | 🏆 **Claim** |
| :---: | :---: | :---: |
| Pay 10 LIFE, lock the SUI prize in a vault | Join the quest, do it in real life, submit a proof link | Get approved, claim your share straight from the vault |

</div>

## 🔄 How a quest works

```mermaid
sequenceDiagram
    actor O as Organiser
    participant C as Sui contract
    actor P as Participant
    O->>C: create_event (burns 10 LIFE, locks SUI in a vault)
    P->>C: join_event
    Note over P: Does the activity in real life
    P->>C: submit_proof (photo or link)
    O->>C: verify_participants (approved addresses)
    P->>C: claim_reward
    C-->>P: SUI reward per person
```

Each quest moves through four states: **PENDING → RUNNING → ENDED → VERIFIED**. The app also derives the state from the start and end times, so a quest shows as running or ended without waiting for an on-chain update.

## ✨ Key features

- **Explore Quests**: every quest on the network, with its image, prize per person, participant count and time left.
- **Create Quest**: name, description, proof instructions, schedule, participant cap and SUI prize. The **10 LIFE** fee is burned.
- **Proof and verification**: participants submit a proof link; the organiser reviews the submissions and approves addresses in one transaction.
- **Claim rewards**: approved participants withdraw their share directly from the quest's vault.
- **Dashboard**: the quests you created and the ones you joined, with their submissions.
- **LIFE token**: swap SUI for LIFE at **1 SUI = 1,000 LIFE** in the *Buy LIFE* modal.
- **Live balances**: SUI and LIFE balances in the header refresh every 5 seconds.

<img src="docs/images/quests.png" width="100%" alt="Explore Quests page showing quest cards for a 5K run, beach cleanup, builders meetup, tree planting, blood donation and cycling tour" />

<img src="docs/images/create-and-buy.png" width="100%" alt="Create New Quest form next to the Buy LIFE Tokens swap modal" />

## 🧰 Tech stack

| Layer | Technology |
| --- | --- |
| Chain | **Sui Testnet**, Move packages for quests (`event`) and the LIFE token (`life_token`) |
| Wallet and RPC | **@mysten/dapp-kit**, **@mysten/sui** (transactions, coin queries) |
| UI | **React 19**, TypeScript, Tailwind CSS, Plus Jakarta Sans |
| Data | **TanStack Query** for chain reads and mutations |
| Build | **Vite 6** |

## 🚀 Running locally

```bash
git clone https://github.com/hanchyp/sui-life.git
cd sui-life
pnpm install
pnpm dev            # http://localhost:3000
```

No API keys are needed: the app talks to public Sui Testnet RPC. Contract package and object IDs live in [`src/config/contract.ts`](src/config/contract.ts); point them at your own deployment if you republish the Move packages.

## 📁 Project structure

```
src/
├── App.tsx              # tabs, wallet header, quest detail routing
├── components/          # EventList, EventCard, EventDetail, CreateEventForm,
│                        # Dashboard, BuyLifeModal, WalletConnect, Toast …
├── hooks/               # one hook per contract call: useCreateEvent, useJoinEvent,
│                        # useSubmitProof, useVerifyParticipants, useClaimReward, useBuyLife …
├── config/contract.ts   # package IDs, shared objects, function names
├── types/               # Event, Submission, status codes
└── constants/           # icons
```

---

<div align="center">

Built with ❤️ by [hanchyp](https://github.com/hanchyp)

</div>
