# Kominote TWOKECRYPTO

# Chapit 3: Baz Sistèm Distribye

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Defini sistèm distribye ak karakteristik yo
- Eksplike teyorèm CAP ak enplikasyon li yo
- Konprann Tolerans Fot Bizanten ak enpòtans li
- Dekri achitekti rezo peer-to-peer
- Analize diferan topoloji rezo ki itilize nan blokchen

---

## 3.1 Konprann Sistèm Distribye

Yon **sistèm distribye** se yon koleksyon òdinatè endepandan ki parèt pou itilizatè yo kòm yon sèl sistèm koheran. Òdinatè yo kominike epi kowòdone aksyon yo lè yo pase mesaj atravè yon rezo.

### Karakteristik Sistèm Distribye

```
┌─────────────────────────────────────────────────────────────┐
│              Distribye System Pwopriyete                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Konkirans - Konpozan egzekite anmenmtan         │
│  2. Pa gen Lòdj Global - Pa gen yon sèl referans tan              │
│  3. Echèk Endepandan - Konpozan echwe endepandaman    │
│  4. Pasaj Mesaj - Kominikasyon atravè rezo             │
│  5. Eterojeneite - Diferan materyèl/lojisyèl/rezo    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Poukisa Sistèm Distribye?

| Motivasyon | Deskripsyon |
|------------|-------------|
| **Ekalabilite** | Ajoute plis nè pou jere chaj ki ogmante |
| **Fyabilite** | Sistèm kontinye malgre echèk nè |
| **Pèfòmans** | Tretman paralèl atravè plizyè nè |
| **Distribisyon Jewografik** | Sèvi itilizatè pi pre lokasyon yo |
| **Efikasite Pri** | Itilize materyèl komen olye sipè-òdinatè |

### Santralize vs Distribye vs Desantralize

```
    Santralize              Distribye              Desantralize
         │
         ●                    ●─────●                   ●─────●
        /│\                   │\   /│                  /│\   /│\
       / │ \                  │ \ / │                 / │ \ / │ \
      ●  ●  ●                 ●──●──●                ●──●─●─●──●
                              │ / \ │                 \ │ / \ │ /
                              │/   \│                  \│/   \│/
                              ●─────●                   ●─────●

    Yon sèl point           Plizyè sèvè          Non santral
    de control             kowòdone              otorite
```

**Distribye ≠ Desantralize**
- **Distribye**: Kalkil gaye atravè plizyè nè (ka toujou gen kontwòl santral)
- **Desantralize**: Okenn antite pou kont li pa gen kontwòl sou tout sistèm nan

blokchen se **toulède** distribye ak desantralize.

### Defi Sistèm Distribye

1. **Patisyon Rezo**: Separasyon rezo ka izole gwoup nè
2. **Latans**: Mesaj yo pran tan pou vwayaje ant nè yo
3. **Lòd**: Detèmine sekans evènman atravè nè yo
4. **Konsistans**: Kenbe tout kopi done yo senkronize
5. **Deteksyon Echèk**: Distenge ant nè ki lan ak nè ki echwe

---

## 3.2 Teyorèm CAP

**Teyorèm CAP**, ke Eric Brewer te pwopoze an 2000 epi Seth Gilbert ak Nancy Lynch te pwouve an 2002, deklare ke yon sistèm distribye ka bay omaksimòm de nan twa garanti an menm tan.

### Twa Garanti yo

```
                         Konsistans (C)
                              ▲
                             /|\
                            / | \
                           /  |  \
                          /   |   \
                         /    |    \
                        /     |     \
                       /      |      \
                      /   CA  |  CP   \
                     /        |        \
                    ────────────────────
                   /          |          \
                  /     AP    |           \
                 ▼            ▼            ▼
        Disponiblite (A)              Patisyon
                                     Tolerans (P)
```

#### Konsistans (C)
Chak lekti resevwa ekriti ki pi resan an oswa yon erè. Tout nè yo wè menm done an menm tan.

#### Disponibilite (A)
Chak demann resevwa yon repons (pa erè), san garanti ke li gen ekriti ki pi resan an.

#### Tolerans Patisyon (P)
Sistèm nan kontinye opere malgre patisyon rezo (kase kominikasyon ant nè).

### Konpromi yo

Paske patisyon rezo inevitab nan sistèm distribye reyèl, chwa pratik la se ant:

| Tip Sistèm | Garanti | Konpromi | Egzanp |
|-------------|------------|-----------|---------|
| **CP** | Konsistans + Tolerans Patisyon | Ka vin pa disponib pandan patisyon | Baz done tradisyonèl (pandan echèk) |
| **AP** | Disponibilite + Tolerans Patisyon | Ka retounen done ansyen | DNS, Cassandra |
| **CA** | Konsistans + Disponibilite | Pa ka jere patisyon | Baz done yon sèl nè |

### CAP ak blokchen

Sistèm blokchen yo tipikman priyorize diferan aspè:

```
┌─────────────────────────────────────────────────────────────┐
│                   blokchen CAP Konpwomi                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Bitkwen/Eteryòm (piblik chains):                          │
│  ├── Patisyon Tolerant: Wi - continues despite patisyons │
│  ├── Eventually Consistent: Data converges over time        │
│  └── Woly Available: Nodes can always soumèt tranzaksyons │
│                                                              │
│  Result: AP system ak eventual konsistans                 │
│                                                              │
│  ──────────────────────────────────────────────────────────  │
│                                                              │
│  Hyperledger Fabric (otorize chains):                  │
│  ├── Patisyon Tolerant: Limited - requires quorum          │
│  ├── Strong Konsistans: Immediate finalite                 │
│  └── Limited Disponiblite: May halt without quorum          │
│                                                              │
│  Result: CP system ak strong konsistans                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konsistans Eventyèl

Anpil sistèm blokchen itilize **konsistans eventyèl**: si pa gen nouvo mizajou, finalman tout nè yo pral retounen menm valè a.

```
Timeline de Eventual Konsistans:

Time ─────────────────────────────────────────────────►

Nod A: [v1]────[v2]─────────[v2]─────[v2]─────[v2]
                  │
Nod B: [v1]──────┼────[v1]──[v2]─────[v2]─────[v2]
                  │           ▲
Nod C: [v1]──────┼────[v1]───┼──[v1]─[v2]─────[v2]
                  │           │       ▲
                Write      Pwopagasyon   All consistent
```

---

## 3.3 Tolerans Fot Bizanten

**Tolerans Fot Bizanten (BFT)** se kapasite yon sistèm distribye pou rive nan konsansis malgre kèk nè ki malveyan oswa defektye nan fason abitrè.

### Pwoblèm Jeneral Bizanten yo

```
┌─────────────────────────────────────────────────────────────┐
│              The Bizanten Generals Pwoblèm                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Scenario: Generals must coordinate an atak                │
│  Challenge: Some generals may be traitors                    │
│                                                              │
│           General A (Loyal)                                  │
│              /    \                                          │
│         "Atak"  "Atak"                                   │
│            /        \                                        │
│  General B (Loyal)   General C (Traitor)                    │
│           \          /                                       │
│        "Atak"  "Retreat" ← Sends conflicting mesaj     │
│             \      /                                         │
│           General D (Loyal)                                  │
│                                                              │
│  Pwoblèm: How can loyal generals rive nan akò?            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Tip Echèk yo

```
Failure Tip Hierarchy:

┌───────────────────────────────────────┐
│         Bizanten Failures            │  ← Most severe
│  (Arbitrary/malicious konpòtman)       │
│  ┌───────────────────────────────┐   │
│  │      Omission Failures        │   │
│  │  (Fail nan send/receive)       │   │
│  │  ┌───────────────────────┐   │   │
│  │  │    Crash Failures     │   │   │  ← Least severe
│  │  │  (Stop ak stay down) │   │   │
│  │  └───────────────────────┘   │   │
│  └───────────────────────────────┘   │
└───────────────────────────────────────┘
```

| Tip Echèk | Deskripsyon | Egzanp |
|--------------|-------------|---------|
| **Krach** | Nè sispann epi pa rekipere | Sèvè pèdi kouran |
| **Omisyon** | Nè echwe voye oswa resevwa mesaj | Pwoblèm rezo |
| **Bizanten** | Nè konpòte abitrèman (enkli malveyans) | Nè pirate ki voye fo done |

### Egzijans Konsansis BFT

Pou yon sistèm tolere **f** nè Bizanten (defektye), li bezwen omwen **3f + 1** nè total.

```
Total Nodes (n) = 3f + 1

Egzanps:
┌──────────────────┬─────────────────┬────────────────┐
│ Bizanten Nodes  │ Total Nesesè  │ Honest Needed  │
├──────────────────┼─────────────────┼────────────────┤
│ f = 1            │ n = 4           │ 3              │
│ f = 2            │ n = 7           │ 5              │
│ f = 3            │ n = 10          │ 7              │
│ f = 10           │ n = 31          │ 21             │
│ f = 33           │ n = 100         │ 67             │
└──────────────────┴─────────────────┴────────────────┘
```

### Tolerans Fot Bizanten Pratik (PBFT)

**PBFT**, ke Castro ak Liskov te prezante an 1999, te premye algorit BFT pratik pou sistèm asenkwòn.

```
PBFT Pwotokòl Phases:

Kliyan              Primary           Replica 1          Replica 2
   │                   │                  │                  │
   │───Demann────────►│                  │                  │
   │                   │                  │                  │
   │                   │──Pre-prepare────►│                  │
   │                   │──Pre-prepare─────────────────────►│
   │                   │                  │                  │
   │                   │◄─────Prepare─────│                  │
   │                   │◄─────Prepare────────────────────────│
   │                   │─────Prepare─────►│                  │
   │                   │─────Prepare──────────────────────►│
   │                   │                  │─────Prepare────►│
   │                   │                  │◄────Prepare─────│
   │                   │                  │                  │
   │                   │◄─────Commit──────│                  │
   │                   │◄─────Commit─────────────────────────│
   │                   │──────Commit─────►│                  │
   │                   │──────Commit──────────────────────►│
   │                   │                  │                  │
   │◄──────Reply───────│                  │                  │
   │◄──────Reply──────────────────────────│                  │
   │◄──────Reply───────────────────────────────────────────│
   │                   │                  │                  │
```

### BFT nan blokchen

Diferan blokchen jere fot Bizanten diferamman:

| blokchen | Mekanis BFT | Tolerans Fot |
|------------|---------------|-----------------|
| **Bitkwen** | Prèv Travay | 50% hashpower |
| **Eteryòm 2.0** | Prèv Patisipasyon | 33% patisipasyon |
| **Tendermint** | Baze sou PBFT | 33% validatè |
| **Hyperledger** | PBFT/Raft | 33% nè |

---

## 3.4 Rezo Peer-to-Peer

Yon **rezo peer-to-peer (P2P)** se yon achitekti distribye kote patisipan (peer) yo pataje resous dirèkteman san yon sèvè santral.

### P2P vs Kliyan-Sèvè

```
Kliyan-Server Model:              Peer-to-Peer Model:

     ┌─────────┐                    ┌─────┐
     │ Server  │                    │Peer1│
     └────┬────┘                    └──┬──┘
          │                            │
    ┌─────┼─────┐                 ┌────┼────┐
    │     │     │                 │    │    │
    ▼     ▼     ▼              ┌──┴─┐  │  ┌─┴──┐
 Kliyan Kliyan Kliyan          │Peer│──┼──│Peer│
                               │ 2  │  │  │ 4  │
 - Central point de failure    └────┘  │  └────┘
 - Server controls resous      │    │    │
 - Kliyans are consumers       ┌──┴────┴────┴──┐
                               │    Peer 3     │
                               └───────────────┘

                               - Non yon sèl point de failure
                               - All pè are equal
                               - Resous are distribye
```

### Tip Rezo P2P

#### 1. P2P San Estrikti

Nè yo konekte o aza san okenn òganizasyon.

```
Unstructured Rezo:

    ●───●───●
    │ ╲ │ ╱
    ●───●───●
      ╲ │ ╱
        ●

- Simple nan build
- Inondasyoning pou search
- Inefficient routing
- Egzanps: Gnutella (early), Bitkwen
```

#### 2. P2P Estriktire

Nè yo òganize lè yo itilize distribye hash tables (DHT).

```
Structured Rezo (DHT):

      ┌───────────────────┐
      │                   │
    ●─┼───●───────●───────●
    │ │   │       │       │
    │ │   │       │       │
    ●─┼───●───────●───────●
      │                   │
      └───────────────────┘

- Organized topology
- O(log n) lookups
- Efficient routing
- Egzanps: Kademlia, Chord
```

#### 3. P2P Ibrid

Konbine P2P ak kèk eleman santralize.

```
Hybrid Rezo:

    ┌─────────────────┐
    │  Super Nodes    │
    │    ●─────●      │
    └────┬─────┬──────┘
         │     │
    ┌────┴─┐ ┌─┴────┐
    │●●●●●│ │●●●●● │
    │Pè│ │Pè │
    └──────┘ └──────┘

- Super nodes coordinate
- Regular pè connect nan super nodes
- Balance de efficiency ak desantralization
- Egzanps: Skype (original), some Bitkwen nodes
```

### P2P nan blokchen

```
┌─────────────────────────────────────────────────────────────┐
│              blokchen P2P Rezo Roles                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Nod Konplèes:                                                 │
│  ├── Store konplè blokchen                              │
│  ├── Validate all tranzaksyons ak blòk                   │
│  ├── Relè done nan other nodes                              │
│  └── Enforce konsansis rules                                │
│                                                              │
│  Nod Lejèes (SPV):                                         │
│  ├── Store sèlman blòk antèt                               │
│  ├── Verify tranzaksyons using Merkle proofs                │
│  └── Rely sou nod konplèes pou done                            │
│                                                              │
│  Minen/Validatè Nodes:                                     │
│  ├── All kapasite de nod konplèes                         │
│  ├── Create nouvo blòk                                      │
│  └── Earn rekonpanss                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Pwotokòl Gossip

Rezo blokchen itilize **pwotokòl gossip** pou pwopaje enfòmasyon efikasman.

```
Pwotokòl Tikomèraj Message Pwopagasyon:

Time 0:     ●                    Sèlman Nod A has message
           (A)

Time 1:     ●───────●            A tells B
           (A)     (B)

Time 2:     ●───────●            A tells C, B tells D
           (A)     (B)
            │       │
            ●       ●
           (C)     (D)

Time 3:     ●───────●            Exponential spread
           (A)     (B)
            │╲     ╱│
            ● ╲   ╱ ●
           (C) ╲ ╱ (D)
                ╳
            ●  ╱ ╲  ●
           (E)    (F)
```

Pwopriyete:
- **Pwobabilis**: Chak nè chwazi o aza peer pou enfòme
- **Epidemik**: Enfòmasyon gaye eksponansyèlman
- **Wòbis**: Travay menm ak echèk nè
- **Ekalab**: O(log n) wonn pou rive nan tout nè

---

## 3.5 Topoloji Rezo

**Topoloji rezo** dekri kijan nè yo aranje ak konekte nan yon rezo.

### Topoloji Komen

```
1. FULL MESH                    2. PARTIAL MESH

   ●─────────●                     ●─────────●
   │╲       ╱│                     │         │
   │ ╲     ╱ │                     │         │
   │  ╲   ╱  │                     │         │
   │   ╲ ╱   │                     │         │
   │    ╳    │                     │         │
   │   ╱ ╲   │                     │         │
   │  ╱   ╲  │                     │         │
   │ ╱     ╲ │                     │         │
   │╱       ╲│                     │         │
   ●─────────●                     ●─────────●

   Every nod connected           Some direct koneksyons
   nan every other nod            Most efficient pou blokchen


3. STAR                         4. RING

        ●                             ●───●
       /│\                           /     \
      / │ \                         ●       ●
     /  │  \                         \     /
    ●   ●   ●                         ●───●
     \  │  /
      \ │ /                        Each nod connected
       \│/                         nan exactly 2 neighbors
        ●

   Central hub (not pou blokchen)
```

### Topoloji Rezo blokchen

Pifò blokchen itilize **topoloji graf o aza**:

```
Owaza Graph Topology:

    ●───●       ●───●
    │╲ ╱│       │   │
    │ ╳ │       │   │
    │╱ ╲│       │   │
    ●───●───────●───●
        │       │
        │       │
    ●───●───●───●───●
    │   │   │   │
    ●   ●   ●   ●

Pwopriyete:
- Mwayèn path length: O(log n)
- Resilient nan owaza failures
- Difficult nan patisyon intentionally
- Self-organizing
```

### Metrik Rezo

| Metrik | Deskripsyon | Enpòtans |
|--------|-------------|------------|
| **Degre** | Kantite koneksyon pa nè | Pi wo = pi rezistan |
| **Dyamèt** | Chemen pi kout maksimòm | Afekte tan pwopagasyon |
| **Regwoupman** | Kijan vwazen yo konekte | Afekte redondans |
| **Konektivite** | Minimòm nè pou dekonekte | Mezire rezistans atak |

### Atak Eclipse

Yon **atak eclipse** izole yon nè lè li kontwole tout koneksyon li yo.

```
Normal Rezo:                 Atak Eklips:

    ●───●───●                       ●───●───●
    │   │   │                       │   │   │
    ●───●───●                       ●   ●   ●
    │   │   │                           ▲
    ●───●───●                     ╔═════╪═════╗
        ▲                         ║ Ataker  ║
        │                         ║  Nodes    ║
     Sib                       ║     │     ║
                                  ║  ●──●──●  ║
                                  ║  │  │  │  ║
                                  ║  ●──●──●  ║
                                  ╚═════╪═════╝
                                       │
                                    Sib
                                  (isolated)
```

**Mitigasyon**:
- Seleksyon peer divèsifye
- Limite koneksyon pa IP/sous-rezo
- Itilize plizyè pwotokòl (DNS seeds, nè kode di)
- Siveyans pou anomali rezo

---

## 3.6 Rezime Chapit la

### Pwen Kle yo

1. **Sistèm distribye** gaye kalkil atravè plizyè nè endepandan ki kowòdone atravè pasaj mesaj.

2. **Teyorèm CAP** deklare ke sistèm distribye dwe fè konpromi ant konsistans, disponibilite, ak tolerans patisyon—blokchen tipikman chwazi AP ak konsistans eventyèl.

3. **Tolerans Fot Bizanten** pèmèt sistèm yo fonksyone kòrèkteman menm lè kèk nè malveyan, ki mande 3f+1 nè pou tolere f echèk Bizanten.

4. **Rezo peer-to-peer** elimine sèvè santral, ki fè blokchen rezistan ak anti-sansir.

5. **Topoloji rezo** afekte pèfòmans, sekirite, ak rezilyans—rezo blokchen tipikman itilize topoloji graf o aza ak pwotokòl gossip.

### Tèm Kle yo

- **Sistèm Distribye**: Plizyè òdinatè ki parèt kòm yon sèl sistèm
- **Teyorèm CAP**: Konpromi Konsistans, Disponibilite, Tolerans Patisyon
- **Fot Bizanten**: Konpòtman nè abitrè oswa malveyan
- **BFT**: Tolerans Fot Bizanten
- **P2P**: Achitekti rezo peer-to-peer
- **Pwotokòl Gossip**: Pwopagasyon enfòmasyon epidemik
- **Topoloji Rezo**: Aranjman ak koneksyon nè
- **Atak Eclipse**: Izole yon nè nan rezo a

### Kesyon Revizyon

1. Ki diferans ant yon sistèm desantralize ak yon sistèm distribye?
2. Poukisa yon sistèm distribye dwe chwazi ant CP ak AP pandan patisyon rezo?
3. Konbyen nè total bezwen pou tolere 5 echèk Bizanten?
4. Ki avantaj rezo P2P san estrikti vs estriktire?
5. Kijan pwotokòl gossip reyalize pwopagasyon mesaj efikas?

### Egzèsis Pratik

1. Konfigire yon aplikasyon chat P2P senp pou konprann pasaj mesaj.
2. Simile konpromi CAP ak yon baz done plizyè nè.
3. Kouri yon Bitkwen nod konplè epi obsève koneksyon peer.

### Lekti Apwofondi

- Tanenbaum, A.S. & Van Steen, M. "Distribye Systems: Principles ak Paradigms"
- Lamport, L. et al. "The Bizanten Generals Pwoblèm" (1982)
- Castro, M. & Liskov, B. "Practical Bizanten Fot Tolerans" (1999)

---

*Chapit Anvan: [Chapit 2: Fondasyon Kriptografik](chapit02-kriptografi.md)*

*Pwochen Chapit: [Chapit 4: Mekanis Konsansis](chapit04-konsansis.md)*
