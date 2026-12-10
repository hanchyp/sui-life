<div align="center">

<img src="docs/images/banner.png" alt="SuiLife: real-life quests, on-chain rewards" width="100%">

# SuiLife

### Real-life quests. On-chain rewards.

A quest board on Sui where organisers lock a SUI prize for a real-world activity, and the people who show up claim it straight from the vault.

![Sui Testnet](https://img.shields.io/badge/Sui_Testnet-4DA2FF?style=flat-square&logo=sui&logoColor=white)
![Move](https://img.shields.io/badge/Move-1E1E1E?style=flat-square&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript 5.8](https://img.shields.io/badge/TypeScript_5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite 6](https://img.shields.io/badge/Vite_6-646CFF?style=flat-square&logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query_5-FF4154?style=flat-square&logo=reactquery&logoColor=white)

[Live demo](https://sui-life.vercel.app) · [See the demo](#-demo) · [Key features](#-key-features) · [Run it locally](#-running-locally)

</div>

> [!TIP]
> **Set your Sui wallet to Testnet** before you open the [live demo](https://sui-life.vercel.app). Grab test SUI from the faucet, swap a little for LIFE under *Buy LIFE*, and you can post your first quest.

> [!NOTE]
> The quests in the screenshots are **sample data** from a local build. The live board starts empty until someone creates a quest.

---

## 🧩 Problem

A community that runs a fun run or a beach cleanup usually pays participants with cash or bank transfers after the event.

- **No-shows**: people sign up for free and don't come;
- **Manual payouts**: prize money moves through spreadsheets and transfers, with no public record;
- **Trust**: participants can't check that the prize exists until they are paid.

## 💡 Solution

SuiLife puts the prize **on-chain before the quest starts**. The organiser locks SUI in a vault when they create the quest, participants submit proof after they take part, and the contract pays each approved person **the same share** of the vault.

<div align="center">

| 🏁 **Create** | 📸 **Prove** | 🏆 **Claim** |
|:---:|:---:|:---:|
| Burn 10 LIFE, describe the activity and lock the SUI prize. | Join, do it in real life, then submit a proof link. | Once approved, withdraw your share from the vault. |

</div>

## 🎬 Demo

<div align="center">
<img src="docs/images/demo.gif" alt="Scrolling the Explore Quests board, opening Create Quest and typing Beach Cleanup Parangtritis, then opening Buy LIFE and typing 2.5 SUI, which shows 2500 LIFE" width="720">

<sub>Browsing quests, starting a new one, and swapping 2.5 SUI for 2,500 LIFE.</sub>
</div>

## ✨ Key features

### 🗺️ Explore Quests

Every quest on the network appears as a card with its cover photo, the organiser's address, the **SUI reward pool**, how many spots are taken (for example *64/100*) and the time left. A badge shows the state: *Pending* before the start time, *Running* during the quest, then *Ended* and *Verified*. The state is worked out from the start and end times too, so a card flips to *Running* on time without an extra transaction.

<img src="docs/images/quests.png" alt="Explore Quests board with cards for Solo Car Free Day 5K Run (50 SUI), Beach Cleanup Parangtritis (30 SUI) and Sui Builders Meetup Jogja (25 SUI), each with a Join Quest button" width="100%">

### 🏁 Create a quest

The *Create Quest* form asks for a name, a description, **step-by-step proof instructions** (for example *take a selfie at the finish line and share the Google Drive link*), a cover image URL, start and end times, a participant cap and the total SUI prize. Creating a quest **burns 10 LIFE** as an anti-spam fee and moves the prize into a vault object owned by the quest.

<img src="docs/images/create-quest.png" alt="Create New Quest form filled in with Solo Car Free Day 5K Run, a description and proof instructions" width="100%">

### ✅ Proof, verification and payout

1. **Join**: a participant joins a running quest and receives a *Participant* object.
2. **Submit proof**: they paste the link described in the instructions; it is stored as a *Submission* object.
3. **Verify**: the organiser opens the quest, ticks the submissions that are valid and approves them in **one transaction**.
4. **Claim**: each approved participant withdraws the quest's fixed **reward per person** from the vault. The card tracks *Approved*, *Claimed* and *Total Claimed*.

```mermaid
sequenceDiagram
    actor O as Organiser
    participant C as Sui contract
    actor P as Participant
    O->>C: create_event (burn 10 LIFE, lock SUI in vault)
    P->>C: join_event
    Note over P: Takes part in real life
    P->>C: submit_proof (link)
    O->>C: verify_participants (approved addresses)
    P->>C: claim_reward
    C-->>P: SUI share
```

### 🪙 LIFE token

LIFE is the app's own coin, used to pay the quest fee. *Buy LIFE* swaps SUI at a fixed rate of **1 SUI = 1,000 LIFE** through the token contract's vault. The header shows your SUI and LIFE balances and refreshes them **every 5 seconds**.

<img src="docs/images/buy-life.png" alt="Buy LIFE Tokens modal: paying 2.5 SUI and receiving 2500 LIFE, with a Confirm Swap button" width="100%">

### 📊 Dashboard

*Dashboard* splits your activity into **Joined Quests** and **Created Quests**. For quests you joined it shows whether your proof was submitted and lets you claim. For quests you created it leads to the verification screen.

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Chain | **Sui Testnet**, Move packages `event` (quests, vaults) and `life_token` (LIFE coin) |
| Wallet and RPC | **@mysten/dapp-kit** 0.19 and **@mysten/sui** 1.45 |
| UI | **React 19**, TypeScript 5.8, Tailwind CSS, Plus Jakarta Sans |
| Data | **TanStack Query 5**: one hook per contract call |
| Build | **Vite 6** |

## 🚀 Running locally

```bash
git clone https://github.com/hanchyp/sui-life.git
cd sui-life
pnpm install      # React, dapp-kit, Sui SDK
pnpm dev          # Vite dev server on http://localhost:3000
```

No API keys or `.env` are needed: the app reads from the public Sui Testnet RPC. Package and shared-object IDs live in [`src/config/contract.ts`](src/config/contract.ts). Change them if you publish the Move packages yourself.

## 📁 Project structure

```
src/
├── App.tsx               # tabs, wallet header with SUI/LIFE balances, quest detail view
├── components/           # EventList, EventCard, EventDetail, CreateEventForm,
│                         # Dashboard, BuyLifeModal, WalletConnect, Toast
├── hooks/                # one hook per contract call: useCreateEvent, useJoinEvent,
│                         # useSubmitProof, useVerifyParticipants, useClaimReward, useBuyLife
├── config/contract.ts    # package IDs, shared objects, function names
└── types/                # Event, Submission, status codes
```

---

<div align="center">

Built with ❤️ by [hanchyp](https://github.com/hanchyp)

</div>
