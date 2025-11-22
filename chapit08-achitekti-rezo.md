# Kominote TWOKECRYPTO

# Chapit 8: Achitekti Rezo

## Objektif Aprantisaj
Lè ou fini chapit sa a, ou pral kapab:
- Idantifye diferan tip noud ak wòl yo
- Konprann pwotokòl rezo blokchen
- Eksplike kijan done pwopaje atravè rezo a
- Analize konsiderasyon sekirite rezo
- Konprann defi eskalabilite ak solisyon

---

## 8.1 Tip Noud ak Wòl

Yon rezo blokchen konpoze de plizyè tip noud, chak sèvi diferan fonksyon.

### Klasifikasyon Noud

```
┌─────────────────────────────────────────────────────────────┐
│                    TIP NOUD blokchen                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  NOUD KONPLÈ                                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Estoke istwa blokchen konplè                    │   │
│  │ • Valide tout tranzaksyon ak blòk                  │   │
│  │ • Aplike tout règ konsansis                        │   │
│  │ • Ka verifye nenpòt tranzaksyon endepandaman       │   │
│  │ • Relè done bay lòt noud                           │   │
│  │ • Depo: 500+ GB (Bitkwen), 1+ TB (Eteryòm)        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  NOUD ACHIV                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Tout kapasite noud konplè                        │   │
│  │ • Estoke TOUT eta istorik                          │   │
│  │ • Ka kesyone nenpòt eta pase                       │   │
│  │ • Nesesè pou eksploratè blòk                       │   │
│  │ • Depo: 12+ TB (Eteryòm)                          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  NOUD LEJÈ (SPV)                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Estoke sèlman tèt blòk                           │   │
│  │ • Verifye tranzaksyon atravè prèv Merkle           │   │
│  │ • Fè konfyans noud konplè pou done                 │   │
│  │ • Bezwen resous ba                                 │   │
│  │ • Depo: ~50 MB                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  NOUD MINING/VALIDATÈ                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Kapasite noud konplè                             │   │
│  │ • Kreye nouvo blòk                                 │   │
│  │ • Patisipe nan konsansis                           │   │
│  │ • Touche rekonpans blòk ak frè                     │   │
│  │ • Bezwen materyèl adisyonèl (PoW) oswa patisipasyon (PoS) │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Tip Noud Eteryòm (Apre Fusion)

```
Achitekti Noud Eteryòm:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌─────────────────────┐    ┌─────────────────────┐        │
│  │  KLIYAN EGZEKISYON  │◄──►│  KLIYAN KONSANSIS   │        │
│  │  (Kouch Egzekisyon) │    │  (Baliz Chèn)     │        │
│  ├─────────────────────┤    ├─────────────────────┤        │
│  │ • Geth              │    │ • Prysm             │        │
│  │ • Nethermind        │    │ • Lighthouse        │        │
│  │ • Besu              │    │ • Teku              │        │
│  │ • Erigon            │    │ • Nimbus            │        │
│  │ • Reth              │    │ • Lodestar          │        │
│  └─────────────────────┘    └─────────────────────┘        │
│           │                          │                      │
│           │    Engine API            │                      │
│           └──────────────────────────┘                      │
│                                                              │
│  Kliyan Egzekisyon:         Kliyan Konsansis:               │
│  • Egzekisyon tranzaksyon   • Konsansis PoS                 │
│  • Jesyon eta               • Devwa validatè                │
│  • EVM                      • Pwopozisyon blòk              │
│  • Mempool                  • Atestasyon                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Distribisyon Noud ak Sante

```
Metrik Sante Rezo:

┌─────────────────────────────────────────────────────────────┐
│  Metrik                      │ Bitkwen    │ Eteryòm        │
├────────────────────────────┼────────────┼───────────────────┤
│  Noud Konplè                │ ~17,000    │ ~6,000            │
│  Distribisyon Jewografik    │ Mondyal    │ Mondyal           │
│  Divèsite Kliyan            │ Wo         │ Ap amelyore       │
│  Kondisyon Minimòm          │ Modere     │ Wo                │
└────────────────────────────┴────────────┴───────────────────┘

Karakteristik Rezo an Sante:
├── Anpil noud distribye jewografikman
├── Plizyè enplemantasyon kliyan
├── Baryè ba pou opere noud konplè
└── Rezistan a pwen echèk inik
```

---

## 8.2 Pwotokòl Rezo

### Pwotokòl Rezo Bitkwen

```
Mesaj Pwotokòl P2P Bitkwen:

┌─────────────────────────────────────────────────────────────┐
│                   KATEGORI MESAJ                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  KONEKSYON:                                                 │
│  ├── version    - Kapasite noud ak wotè blokchen         │
│  ├── verack     - Rekonèt mesaj vèsyon                     │
│  ├── ping/pong  - Kenbe koneksyon an vi                    │
│  └── addr       - Adrès noud konnen                        │
│                                                              │
│  SENKRONIZASYON BLÒK:                                       │
│  ├── getblocks  - Mande envantè blòk                       │
│  ├── inv        - Annonse blòk/tranzaksyon konnen          │
│  ├── getdone    - Mande blòk/tranzaksyon espesifik         │
│  ├── blòk      - Voye done blòk                           │
│  └── antèt    - Voye tèt blòk (SPV)                      │
│                                                              │
│  TRANZAKSYON:                                               │
│  ├── tx         - Voye tranzaksyon                         │
│  ├── mempool    - Mande kontni mempool                     │
│  └── rejte     - Rejte tranzaksyon envalid                │
│                                                              │
│  BLÒK KONPAK (BIP152):                                      │
│  ├── sendcmpct  - Aktive relè blòk konpak                  │
│  ├── cmpctblock - Blòk konpak ak ID TX kout                │
│  └── getblocktxn- Mande tranzaksyon ki manke               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Pwosesis Koneksyon

```
Pwosesis Koneksyon Bitkwen:

Noud A                                           Noud B
   │                                                │
   │──────────── version ──────────────────────────►│
   │             (pwotokòl, sèvis, wotè)            │
   │                                                │
   │◄─────────── version ──────────────────────────│
   │             (pwotokòl, sèvis, wotè)            │
   │                                                │
   │──────────── verack ───────────────────────────►│
   │                                                │
   │◄─────────── verack ───────────────────────────│
   │                                                │
   │             Koneksyon Etabli                   │
   │                                                │
   │──────────── getaddr ──────────────────────────►│
   │                                                │
   │◄─────────── addr ─────────────────────────────│
   │             (lis zanmi konnen)                 │
   │                                                │
```

### Pwotokòl DevP2P Eteryòm

```
Pil Rezo Eteryòm:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Kouch Aplikasyon                                           │
│  ├── eth/68 - Pwotokòl fil Eteryòm                        │
│  ├── snap/1 - Senkronizasyon snapshot eta                  │
│  └── les/4  - Pwotokòl kliyan lejè                         │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  Kouch P2P (DevP2P)                                         │
│  ├── RLPx - Transpò chifre                                 │
│  ├── Dekouvèt Noud v4/v5                                   │
│  └── Jesyon zanmi                                          │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  Kouch Transpò                                              │
│  └── TCP/UDP                                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Tip Mesaj eth/68:
├── Status         - Echanj eta chèn
├── NewBlockHashes - Annonse nouvo blòk
├── Tranzaksyons   - Difize tranzaksyon
├── GetBlockHeaders/BlockHeaders
├── GetBlockBodies/BlockBodies
├── NewBlock       - Pwopaje nouvo blòk
└── NewAnpilTranzaksyonHashes
```

---

## 8.3 Pwopagasyon Done

### Pwopagasyon Blòk

```
Fliks Pwopagasyon Blòk:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Minè kreye blòk                                            │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────┐                                                │
│  │ Noud    │                                                │
│  │  Minè   │                                                │
│  └────┬────┘                                                │
│       │                                                      │
│       │ Voye bay zanmi konekte                              │
│       │                                                      │
│  ┌────┼────┬────────────┐                                   │
│  │    │    │            │                                   │
│  ▼    ▼    ▼            ▼                                   │
│ [P1] [P2] [P3]   ...   [Pn]  Premye so (~1-2 segonn)       │
│  │    │    │            │                                   │
│  │    │    │            │                                   │
│  ▼    ▼    ▼            ▼                                   │
│ [..] [..] [..]   ...   [..]  Dezyèm so                     │
│                                                              │
│  Pwopagasyon konplè: ~6-10 segonn (Bitkwen)                │
│                      ~1-2 segonn (Eteryòm)                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Relè Blòk Konpak

```
Relè Blòk Konpak (BIP 152):

TRADISYONÈL:                      KONPAK:
┌───────────────────┐            ┌───────────────────┐
│ Blòk Konplè       │            │ Blòk Konpak       │
├───────────────────┤            ├───────────────────┤
│ Tèt (80 bayt)    │            │ Tèt (80 bayt)    │
│ TX 1 (250 bayt)  │            │ ID Kout 1 (6 B)   │
│ TX 2 (400 bayt)  │            │ ID Kout 2 (6 B)   │
│ TX 3 (300 bayt)  │            │ ID Kout 3 (6 B)   │
│ ...               │            │ ...               │
│ TX N              │            │ TX Pre-ranpli     │
├───────────────────┤            ├───────────────────┤
│ Total: ~1.5 MB    │            │ Total: ~15 KB     │
└───────────────────┘            └───────────────────┘

Pwosesis:
1. Minè voye blòk konpak ak ID TX kout
2. Reseptè matche ID kout ak mempool
3. Reseptè mande sèlman TX ki manke
4. Pwopagasyon pi rapid!
```

### Pwopagasyon Tranzaksyon

```
Pwopagasyon Tranzaksyon:

Itilizatè               Noud A              Noud B              Noud C
  │                      │                   │                   │
  │── Soumèt TX ────────►│                   │                   │
  │                      │                   │                   │
  │                      │── inv (txid) ────►│                   │
  │                      │                   │                   │
  │                      │◄─ getdone (txid)─│                   │
  │                      │                   │                   │
  │                      │── tx (konplè) ───►│                   │
  │                      │                   │                   │
  │                      │                   │── inv (txid) ────►│
  │                      │                   │                   │
  │                      │                   │◄─ getdone ────────│
  │                      │                   │                   │
  │                      │                   │── tx ────────────►│
  │                      │                   │                   │

Tan Pwopagasyon: ~2-5 segonn pou rive 90% nan rezo
```

### Jesyon Mempool

```
Mempool (Memwa Pil - Depo Memwa):

┌─────────────────────────────────────────────────────────────┐
│                        MEMPOOL                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Objektif: Kenbe tranzaksyon ki pa konfime k ap tann        │
│            inklizyon                                         │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  TX 1: frè=50 sat/vB ████████████                    │   │
│  │  TX 2: frè=45 sat/vB ███████████                     │   │
│  │  TX 3: frè=30 sat/vB ███████                         │   │
│  │  TX 4: frè=20 sat/vB █████                           │   │
│  │  TX 5: frè=10 sat/vB ██                              │   │
│  │  ...                                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Politik:                                                   │
│  ├── Limit gwosè (300 MB defot Bitkwen Core)             │
│  ├── Frè minimòm pou antre                                 │
│  ├── Eviksyon: TX frè pi ba retire lè plen                 │
│  ├── Ranplase-pa-frè (RBF): frè pi wo ranplase pi ba       │
│  └── Ekspirasyon: TX retire apre ~2 semèn                  │
│                                                              │
│  Chak noud gen pwòp mempool li (pa konsansis)              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 8.4 Sekirite Rezo

### Vektè Atak

```
┌─────────────────────────────────────────────────────────────┐
│                   TIP ATAK REZO                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ATAK EKLIPS                                                │
│  ├── Atakan kontwole tout koneksyon viktim                 │
│  ├── Ka bay viktim fo done blokchen                      │
│  ├── Pèmèt double-depans kont viktim                       │
│  └── Pwoteksyon: koneksyon divès, plizyè sous              │
│                                                              │
│  ATAK SYBIL                                                 │
│  ├── Atakan kreye anpil fo idantite noud                   │
│  ├── Ka domine dekouvèt zanmi                              │
│  ├── Ka mennen nan atak eklips                             │
│  └── Pwoteksyon: PoW/PoS rann gwo echèl difisil            │
│                                                              │
│  DETOUNAJ BGP                                               │
│  ├── Atakan rerout trafik entènèt                          │
│  ├── Ka patisyone rezo oswa retade blòk                    │
│  └── Pwoteksyon: koneksyon chifre, siveyans                │
│                                                              │
│  DENI SÈVIS                                                 │
│  ├── Inonde noud ak done envalid                           │
│  ├── Epize resous noud                                     │
│  └── Pwoteksyon: limit to, bani, frè                       │
│                                                              │
│  ATAK BAZE SOU TAN                                          │
│  ├── Manipile vi noud nan tan                              │
│  ├── Afekte ajisteman difikilte                            │
│  └── Pwoteksyon: plizyè sous tan, verifikasyon limit       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mekanis Defans

```
Estrateji Defans Rezo:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  JESYON KONEKSYON                                           │
│  ├── Limite koneksyon pa IP/sous-rezo                         │
│  ├── Mentni divèsite koneksyon sòtan                       │
│  ├── Preferee koneksyon long-tan                            │
│  └── Seleksyon zanmi o aza pou pwopagasyon                 │
│                                                              │
│  VALIDASYON MESAJ                                           │
│  ├── Verifye tout done resevwa                             │
│  ├── Bani zanmi ki voye done envalid                       │
│  ├── Limite nan operasyon koute                             │
│  └── Priyorize pa kou resous                               │
│                                                              │
│  CHIFREMAN                                                  │
│  ├── BIP 324: transpò v2 (Bitkwen)                         │
│  ├── RLPx: transpò chifre (Eteryòm)                       │
│  └── Anpeche analiz trafik ak falsifikasyon                │
│                                                              │
│  SIVEYANS                                                   │
│  ├── Swiv konpòtman zanmi                                  │
│  ├── Detekte anomali                                       │
│  ├── Alèt sou patisyonman                                  │
│  └── Verifikasyon divèsite jewografik                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 8.5 Defi Eskalabilite

### Trilem Eskalabilite

```
Trilem blokchen:

                    Desantralizasyon
                         ▲
                        /|\
                       / | \
                      /  |  \
                     /   |   \
                    /    |    \
                   /     |     \
                  /      |      \
                 /       |       \
                /        |        \
               ──────────┴──────────
              /                      \
             /                        \
        Sekirite ◄──────────────────► Eskalabilite

Konpwomi:
├── Wo Desantralizasyon + Sekirite = Ba Eskalabilite (Bitkwen)
├── Wo Eskalabilite + Sekirite = Ba Desantralizasyon (BSC)
└── Wo Eskalabilite + Desantralizasyon = ? (Rechèch kontinye)
```

### Limitasyon Aktyèl

```
┌─────────────────────────────────────────────────────────────┐
│                   METRIK ESKALABILITE                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  BITCOIN                                                    │
│  ├── Debi: ~7 TPS                                          │
│  ├── Gwosè blòk: 1-4 MB (ak SegWit)                        │
│  ├── Tan blòk: ~10 minit                                   │
│  ├── Finalite: ~60 minit (6 konfimasyon)                   │
│  └── Depo noud konplè: ~500 GB                             │
│                                                              │
│  ETHEREUM                                                   │
│  ├── Debi: ~15-30 TPS                                      │
│  ├── Gwosè blòk: ~80 KB mwayèn                             │
│  ├── Tan blòk: ~12 segonn                                  │
│  ├── Finalite: ~15 minit                                   │
│  └── Depo noud konplè: ~1 TB                               │
│                                                              │
│  VISA (pou konparezon)                                      │
│  ├── Debi: ~24,000 TPS mwayèn                              │
│  ├── Kapasite pik: ~65,000 TPS                             │
│  └── Finalite: Segonn                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Apwòch Eskalabilite

```
Apèsi Solisyon Eskalabilite:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  KOUCH 1 (Sou-Chèn)                                         │
│  ├── Blòk pi gwo                                           │
│  │   └── Plis TX pa blòk, men risk santralizasyon         │
│  ├── Blòk pi rapid                                         │
│  │   └── Plis blòk pa tan, men risk òfelen                │
│  ├── Fragmentasyon                                              │
│  │   └── Pwosesis paralèl atravè shard                    │
│  └── Pi bon teknik siyati                                  │
│      └── Agregasyon Schnorr redui gwosè TX                │
│                                                              │
│  KOUCH 2 (Andeyò-Chèn)                                      │
│  ├── Kanal pèman (Rezo Lightning)                       │
│  │   └── Pèman enstantane, règleman Bitkwen               │
│  ├── Rollup (Optimis, ZK)                              │
│  │   └── Gwoup TX, poste prèv nan L1                      │
│  ├── Sidechain                                             │
│  │   └── Chèn separe ak pon pou chèn prensipal            │
│  └── Kanal eta                                             │
│      └── Mizajou eta andeyò chèn                          │
│                                                              │
│  DISPONIBILITE DONE                                         │
│  ├── Fragmentasyon done (Dankfragmentasyon)                         │
│  ├── Tranzaksyon blob (EIP-4844)                          │
│  └── Echantiyon disponibilite done                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Pwoblèm Kwasans Eta

```
Defi Kwasans Eta:

Ane         Chèn Bitkwen     Eta Eteryòm
2015        ~50 GB           ~1 GB
2017        ~150 GB          ~10 GB
2019        ~250 GB          ~150 GB
2021        ~400 GB          ~600 GB
2023        ~500 GB          ~1 TB+

Pwoblèm:
├── Nouvo noud konplè pran plis tan pou senkronize
├── Kondisyon materyèl pi wo
├── Mwens moun opere noud konplè
└── Risk santralizasyon

Solisyon K ap Eksplore:
├── Ekspirasyon eta (ekspire ansyen eta)
├── Kliyan san eta (prèv olye eta)
├── Lwaye eta (peye pou kenbe eta)
└── Pyebwa Verkle (prèv pi efikas)
```

---

## 8.6 Rezime Chapit

### Pwen Kle

1. **Diferan tip noud sèvi diferan objektif**—soti noud konplè ki aplike tout règ jiska noud lejè ki fè konfyans lòt pou validasyon.

2. **Pwotokòl rezo** defini kijan noud dekouvri youn lòt, pataje done, ak mentni konsansis atravè rezo distribye a.

3. **Pwopagasyon done** dwe rapid ak efikas pou minimize blòk òfelen ak mentni senkronizasyon rezo.

4. **Menas sekirite** enkli atak eklips, atak Sybil, ak atak nivo rezo ki dwe defann kont yo.

5. **Eskalabilite rete yon defi fondamantal**, ak divès solisyon Kouch 1 ak Kouch 2 k ap devlope pou adrese trilem nan.

### Tèm Kle

- **Noud Konplè**: Validatè blokchen konplè
- **Noud Lejè/SPV**: Kliyan verifikasyon senplifye
- **Mempool**: Depo tranzaksyon annatant
- **Pwotokòl Komeraj**: Pwopagasyon mesaj zanmi-a-zanmi
- **Atak Eklips**: Izole yon noud nan rezo a
- **Trilem Eskalabilite**: Konpwomi ant desantralizasyon, sekirite, ak eskalabilite
- **Kouch 2**: Solisyon eskalaj andeyò chèn

### Kesyon Revizyon

1. Ki diferans ant noud konplè, noud achiv, ak noud lejè?
2. Kijan relè blòk konpak amelyore vitès pwopagasyon?
3. Ki defans pwoteje kont atak eklips?
4. Poukisa nou pa ka senpleman ogmante gwosè blòk pou amelyore eskalabilite?
5. Kijan solisyon Kouch 2 ede ak eskalabilite pandan yo mentni sekirite?

### Lekti Adisyonèl

- Dokimantasyon Pwotokòl Rezo P2P Bitkwen
- Spesifikasyon DevP2P Eteryòm
- "Atak Eklipss sou Bitkwen's Peer-to-Peer Rezo" (Heilman et al.)
- Rechèch Eskalabilite Eteryòm

---

*Chapit Anvan: [Chapit 7: Kontra Entèlijan](chapit07-kontra-entèlijan.md)*

*Pwochen Pati: [Pati 3: Aplikasyon Pratik](../pati3-aplikasyon-pratik/chapit09-kriptomonè.md)*
