# Kominote TWOKECRYPTO

# Chapit 10: Finans Desantralize (DeFi)

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Konprann ekosistèm DeFi ak konpozan li yo
- Eksplike ki jan echanj desantralize fonksyone
- Dekri pwotokòl prè ak enprent
- Konprann yield farming ak liquidity mining
- Idantifye risk ak defi nan DeFi

---

## 10.1 Entwodiksyon nan DeFi

**Finans Desantralize (DeFi)** refere a sèvis finansye ki bati sou teknoloji blockchain ki opere san entèmedyè tradisyonèl tankou bank, koutye, oswa echanj.

### Pile DeFi a

```
┌─────────────────────────────────────────────────────────────┐
│                      PILE DeFi                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  KOUCH 4: AGREGASYON                                        │
│  ├── Agregatè rannman (Yearn, Convex)                      │
│  ├── Agregatè DEX (1inch, Paraswap)                        │
│  └── Jesyonè pòtfèy                                         │
│                                                              │
│  KOUCH 3: APLIKASYON                                        │
│  ├── Prè (Aave, Compound)                                  │
│  ├── DEXs (Uniswap, Curve)                                 │
│  ├── Derive (GMX, dYdX)                                    │
│  └── Asirans (Nexus Mutual)                                │
│                                                              │
│  KOUCH 2: AKTIF                                             │
│  ├── Stablecoins (DAI, USDC)                               │
│  ├── Token anbale (WBTC, WETH)                             │
│  └── Token gouvènans (UNI, AAVE)                           │
│                                                              │
│  KOUCH 1: RÈGLEMAN                                          │
│  ├── Ethereum                                               │
│  ├── Kouch 2 (Arbitrum, Optimism)                          │
│  └── Altènatif L1 (Solana, Avalanche)                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### DeFi vs Finans Tradisyonèl

```
┌────────────────────┬─────────────────────┬─────────────────────┐
│ Aspè               │ Finans Tradisyonèl  │ DeFi                │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Aksè               │ Bezwen apwobasyon   │ San pèmisyon        │
│ Orè operasyon      │ Orè biznis          │ 24/7/365            │
│ Vitès              │ Jou (règleman)      │ Minit a segonn      │
│ Transparans        │ Limite              │ Konplè sou chèn     │
│ Kistodi            │ Kistodyal           │ Oto-kistodi         │
│ Entèmedyè          │ Anpil               │ Okenn (kontra entelijan)|
│ Idantite obligatwa │ Wi (KYC/AML)        │ Non (pseuodnim)     │
│ Limit jewografik   │ Wi                  │ Mondyal             │
│ Montan minimòm     │ Souvan wo           │ Nenpòt montan       │
│ Vérifikasyon       │ Limite              │ Nenpòt moun ka verifye|
└────────────────────┴─────────────────────┴─────────────────────┘
```

### Metrik Kle DeFi

```
Valè Total Bloke (TVL) - Endikatè Kle DeFi:

TVL = Sòm tout aktif depoze nan pwotokòl DeFi

TVL Istorik:
┌──────────┬─────────────┬──────────────────────────────────┐
│ Dat      │ TVL         │ Kontèks                          │
├──────────┼─────────────┼──────────────────────────────────┤
│ Jan 2020 │ ~$1B        │ Kòmansman DeFi Summer            │
│ Jan 2021 │ ~$25B       │ Akselerasyon mache towo          │
│ Novanm 2021│ ~$180B    │ Pik mache                        │
│ Jen 2022 │ ~$75B       │ Aprè kriz Luna/UST               │
│ Jan 2024 │ ~$90B       │ Faz rekiperasyon                 │
└──────────┴─────────────┴──────────────────────────────────┘
```

---

## 10.2 Echanj Desantralize (DEXs)

DEX pèmèt echanj kriptomonè pè-a-pè san entèmedyè.

### Tip DEXs

```
┌─────────────────────────────────────────────────────────────┐
│                     TIP DEX                                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  AUTOMATED MARKET MAKERS (AMM)                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Itilize pisin likidite olye kaye lòd             │   │
│  │ • Pri detèmine pa fòmil matematik                   │   │
│  │ • Egzanp: Uniswap, SushiSwap, Curve                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  DEX KAYE LÒD                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Matche lòd tradisyonèl                            │   │
│  │ • Sou chèn oswa ibrid (matche deyò chèn)           │   │
│  │ • Egzanp: dYdX, Serum                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  AGREGATÈ DEX                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Dirije echanj atravè plizyè DEX                   │   │
│  │ • Jwenn pi bon pri                                  │   │
│  │ • Egzanp: 1inch, Paraswap, Cowswap                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mekanik AMM (Uniswap)

```
Constant Product Market Maker:

Fòmil: x × y = k

Kote:
x = Rezèv Token A
y = Rezèv Token B
k = Konstan (likidite)

Egzanp Pisin: ETH/USDC
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Eta Inisyal:                                               │
│  ETH (x): 100          USDC (y): 200,000                    │
│  k = 100 × 200,000 = 20,000,000                             │
│  Pri: 200,000/100 = $2,000 pa ETH                           │
│                                                              │
│  Echanj: Achte 10 ETH                                       │
│  Nouvo x: 90 ETH                                            │
│  y Obligatwa: 20,000,000 / 90 = 222,222 USDC               │
│  Koute: 222,222 - 200,000 = 22,222 USDC                    │
│  Pri efikas: $2,222 pa ETH (11% glisad)                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Koub Pri:
    USDC │
         │╲
         │ ╲
         │  ╲
         │   ╲
         │    ╲
         │     ╲____
         │          ╲____
         │               ╲____
         └────────────────────────── ETH
           x × y = k (ipèbòl)
```

### Pèt Enpèmanan

```
Eksplikasyon Pèt Enpèmanan:

Inisyal: Depoze $1000 ETH + $1000 USDC = $2000 total
Pri ETH: $1000

Senaryo: Pri ETH double a $2000

Si kenbe apa:
├── 1 ETH kounye a vo $2000
├── $1000 USDC pa chanje
└── Total: $3000

Nan pisin likidite (aprè rebalanse):
├── Pisin rebalanse pou kenbe x × y = k
├── Kounye a gen: 0.707 ETH ($1414) + $1414 USDC
└── Total: $2828

Pèt Enpèmanan: $3000 - $2828 = $172 (5.7%)

Pèt Enpèmanan pa Chanjman Pri:
┌─────────────────┬────────────────────┐
│ Chanjman Pri    │ Pèt Enpèmanan      │
├─────────────────┼────────────────────┤
│ 1.25x           │ 0.6%               │
│ 1.50x           │ 2.0%               │
│ 2x              │ 5.7%               │
│ 3x              │ 13.4%              │
│ 4x              │ 20.0%              │
│ 5x              │ 25.5%              │
└─────────────────┴────────────────────┘

Nòt: Rele "enpèmanan" paske pèt la reyalize sèlman sou retrè
Frè echanj ka konpanse pou pèt enpèmanan
```

---

## 10.3 Pwotokòl Prè ak Enprent

### Ki Jan Prè DeFi Fonksyone

```
┌─────────────────────────────────────────────────────────────┐
│                   MODÈL PRÈ DeFi                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PRETÈ (Fournisè)                                           │
│       │                                                      │
│       │ Depoze aktif (ETH, USDC, elatriye)                  │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              PWOTOKÒL PRÈ                           │   │
│  │                 (Aave, Compound)                    │   │
│  │                                                      │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │            PISIN LIKIDITE                   │   │   │
│  │  │                                              │   │   │
│  │  │    Founi: 10,000 ETH                        │   │   │
│  │  │    Prete: 7,000 ETH                         │   │   │
│  │  │    Itilizasyon: 70%                         │   │   │
│  │  │                                              │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│       │                                                      │
│       │ Prete aktif (ak kolateral)                          │
│       ▼                                                      │
│  ENPRENNTÈ                                                   │
│                                                              │
│  To enterè fikse algoritmikman baze sou itilizasyon        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Modèl To Enterè

```
To Enterè Baze sou Itilizasyon:

To Itilizasyon = Prete / Founi

         To      │
         Enterè  │                    ●
                 │                   /│
                 │                  / │
                 │                 /  │ Pwen
                 │                /   │ Optimal
                 │           ●───●    │
                 │          /         │
                 │         /          │
                 │    ●───●           │
                 │   /                │
                 │  /                 │
                 │ /                  │
                 │/                   │
                 └────────────────────┴────────────────
                 0%                  80%            100%
                        To Itilizasyon

Anba optimal: Ogmantasyon to gradyèl
Pi wo pase optimal: Ogmantasyon to rèd (ankouraje ranbousman)
```

### Kolateralizasyon ak Likidite

```
Enprent Kolateralize:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Itilizatè Depoze: 10 ETH @ $2000 = $20,000 kolateral      │
│                                                              │
│  Loan-to-Value (LTV): 75%                                   │
│  Enprent maksimòm: $20,000 × 75% = $15,000                 │
│                                                              │
│  Itilizatè prete: $12,000 USDC                              │
│  Faktè Sante: ($20,000 × 80%) / $12,000 = 1.33             │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  ETH desann a $1500:                                        │
│  Valè kolateral: 10 × $1500 = $15,000                      │
│  Faktè Sante: ($15,000 × 80%) / $12,000 = 1.0              │
│                                                              │
│  LIMIT LIKIDITE RIVE!                                       │
│                                                              │
│  Pwosesis Likidite:                                         │
│  ├── Likidatè ranbouse pòsyon dèt                          │
│  ├── Resevwa kolateral ak rabè (5-15%)                     │
│  ├── Pwotokòl ka pran frè                                  │
│  └── Kolateral ki rete retounen bay itilizatè              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Flash Loans

```
Flash Loans: Prè san kolateral ranbouse nan menm tranzaksyon

┌─────────────────────────────────────────────────────────────┐
│                  TRANZAKSYON FLASH LOAN                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Blòk N, Tranzaksyon:                                       │
│                                                              │
│  Etap 1: Prete 1,000,000 USDC (san kolateral)              │
│       │                                                      │
│       ▼                                                      │
│  Etap 2: Itilize fon pou abitraj/likidite/elatriye         │
│       │  (Achte ETH sou DEX A a $1990)                      │
│       │  (Vann ETH sou DEX B a $2010)                       │
│       │  (Pwofi: ~$10,000)                                  │
│       ▼                                                      │
│  Etap 3: Ranbouse 1,000,000 USDC + 0.09% frè               │
│       │                                                      │
│       ▼                                                      │
│  Etap 4: Kenbe pwofi (~$9,100 aprè frè)                    │
│                                                              │
│  Si ranbousman echwe → Tout tranzaksyon anile              │
│  Pa gen risk pou pwotokòl (tranzaksyon atomik)             │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Ka Itilizasyon:
├── Abitraj ant DEXs
├── Echanj kolateral (refinansman)
├── Oto-likidite (evite penalite)
└── Malerezman: Vektè atak pou eksplwatasyon
```

---

## 10.4 Yield Farming ak Liquidity Mining

### Estrateji Yield Farming

```
┌─────────────────────────────────────────────────────────────┐
│                   YIELD FARMING                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ESTRATEJI BAZ:                                              │
│                                                              │
│  1. Prè                                                      │
│     Depoze USDC → Touche 3-8% APY                          │
│                                                              │
│  2. Pwovizyon Likidite                                      │
│     Ajoute nan pisin DEX → Touche frè echanj (5-50% APY)   │
│                                                              │
│  3. Staking                                                  │
│     Stake token pwotokòl → Touche rekonpans                │
│                                                              │
│  ESTRATEJI AVANSE:                                           │
│                                                              │
│  4. Yield Farming ak Levye                                  │
│     Depoze → Prete → Depoze ankò → Repete                  │
│     Miltipliye rannman (ak risk)                            │
│                                                              │
│  5. Agregasyon Rannman                                      │
│     Itilize Yearn/Convex pou oto-konpoze ak optimize       │
│                                                              │
│  6. Estrateji Delta-Nèt                                     │
│     Kouvri ekspoze pri pandan w ap touche rannman          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Liquidity Mining

```
Mekanik Liquidity Mining:

Pwotokòl distribye token gouvènans pou atire likidite

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Trezò Pwotokòl                                             │
│  └── 10,000,000 token aloke pou mining                     │
│                                                              │
│  Distribisyon:                                               │
│  ├── Pisin A (ETH/USDC): 40% rekonpans                     │
│  ├── Pisin B (BTC/USDC): 30% rekonpans                     │
│  └── Pisin C (TOKEN/ETH): 30% rekonpans                    │
│                                                              │
│  Kalkil Rekonpans Itilizatè:                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Token LP ou      Rekonpans pisin                    │   │
│  │ ─────────────── × ─────────────── = Rekonpans ou   │   │
│  │ Total token LP      pa blòk                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Kalkil APY:                                                 │
│  (Rekonpans token anyèl × Pri token)                        │
│  ────────────────────────────────────── × 100 = APY %      │
│           Valè total bloke                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Sous Rannman

```
Ki Kote Rannman Soti?

┌─────────────────────────────────────────────────────────────┐
│                    SOUS RANNMAN                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  RANNMAN DIRAB:                                              │
│  ├── Frè echanj (DEXs)                                      │
│  ├── Enterè enprent (Pwotokòl prè)                         │
│  ├── Pataj revni pwotokòl                                   │
│  └── Rekonpans staking (Rezo PoS)                          │
│                                                              │
│  RANNMAN KI PA DIRAB/TANPORÈ:                               │
│  ├── Emisyon token (liquidity mining)                       │
│  │   └── Dilye valè token avèk tan                         │
│  ├── Estrikti tankou Ponzi                                  │
│  │   └── Itilizatè bonè peye pa itilizatè ki vin aprè      │
│  └── To ki pa dirab pou atire TVL                          │
│                                                              │
│  SINY AVÈTISMAN:                                             │
│  • APY > 100% pou peryòd pwolonje                          │
│  • Pa gen sous rannman klè                                  │
│  • Bezwen nouvo depo konstan                               │
│  • Ekip anonim                                              │
│                                                              │
│  "Si ou pa konnen kote rannman an soti,                    │
│   se ou menm ki rannman an."                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10.5 Risk ak Defi

### Kategori Risk DeFi

```
┌─────────────────────────────────────────────────────────────┐
│                     RISK DeFi                                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  RISK KONTRA ENTELIJAN                                       │
│  ├── Big kòd ak vilnerabilite                               │
│  ├── Kòd ki pa odit oswa mal odit                          │
│  ├── Kontra ki ka mete ajou (risk kle admin)               │
│  └── Risk konpozabilite (depandans)                         │
│                                                              │
│  RISK EKONOMIK/KONSEPSYON                                    │
│  ├── Manipilasyon oracle                                    │
│  ├── Atak flash loan                                        │
│  ├── Pèt enpèmanan                                          │
│  └── Kaskad likidite                                        │
│                                                              │
│  RISK OPERASYONÈL                                            │
│  ├── Konpwomi kle admin                                     │
│  ├── Atak gouvènans                                         │
│  ├── Rug pulls (ekip malveyant)                            │
│  └── Ekstraksyon MEV                                        │
│                                                              │
│  RISK MACHE                                                  │
│  ├── Volatilite pri token                                   │
│  ├── Risk likidite (pa kapab soti)                         │
│  ├── Depeg stablecoin                                       │
│  └── Korelasyon nan bès mache                              │
│                                                              │
│  RISK REGILATWA                                              │
│  ├── Klasifikasyon sekirite                                 │
│  ├── Sanksyon pwotokòl                                      │
│  └── Restriksyon jewografik                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Eksplwatasyon DeFi Notab

```
Gwo Hack ak Eksplwatasyon DeFi:

┌──────────────┬──────────────┬──────────────────────────────────┐
│ Pwotokòl     │ Pèt          │ Koz                              │
├──────────────┼──────────────┼──────────────────────────────────┤
│ Ronin Bridge │ $625M        │ Kle validatè konpwomi            │
│ (2022)       │              │                                  │
├──────────────┼──────────────┼──────────────────────────────────┤
│ Wormhole     │ $320M        │ Big verifikasyon siyati          │
│ (2022)       │              │                                  │
├──────────────┼──────────────┼──────────────────────────────────┤
│ Nomad Bridge │ $190M        │ Inisyalizasyon enprope           │
│ (2022)       │              │                                  │
├──────────────┼──────────────┼──────────────────────────────────┤
│ Euler Finance│ $197M        │ Flash loan + atak donasyon       │
│ (2023)       │              │ (majorite retounen)              │
├──────────────┼──────────────┼──────────────────────────────────┤
│ Curve        │ $70M         │ Big konpilatè Vyper              │
│ (2023)       │              │ (reentrancy)                     │
└──────────────┴──────────────┴──────────────────────────────────┘

Total pèt DeFi (2020-2024): >$10 milya
```

### Atenyasyon Risk

```
Pratik Sekirite DeFi:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  RECHÈCH (DYOR)                                              │
│  ├── Li odit (men sonje: odit pa garanti)                  │
│  ├── Verifye background ak palmares ekip                    │
│  ├── Konprann mekanik pwotokòl la                          │
│  ├── Revize distribisyon token                              │
│  └── Verifye tan nan pwodiksyon (efè Lindy)                │
│                                                              │
│  GWOSÈ POZISYON                                              │
│  ├── Pa janm envesti plis pase sa ou kapab pèdi           │
│  ├── Divèsifye atravè pwotokòl                             │
│  ├── Evite konsantrasyon nan yon sèl fam                   │
│  └── Konsidere korelasyon nan pòtfèy                       │
│                                                              │
│  PRATIK TEKNIK                                               │
│  ├── Itilize pòtfèy materyèl                               │
│  ├── Verifye adrès kontra                                   │
│  ├── Verifye apwobasyon token (revoke.cash)                │
│  ├── Kòmanse ak ti tranzaksyon tès                         │
│  └── Itilize plizyè pòtfèy                                 │
│                                                              │
│  SIVEYANS                                                    │
│  ├── Mete alèt pou gwo tranzaksyon                         │
│  ├── Swiv anons pwotokòl                                   │
│  ├── Sivèye faktè sante sou prè                            │
│  └── Gen estrateji sòti pare                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10.6 Rezime Chapit

### Pwen Kle yo

1. **DeFi rekreye sèvis finansye** sou blockchain—prè, echanj, derive—san entèmedyè tradisyonèl.

2. **AMM revolisyone echanj** nan itilize pisin likidite ak fòmil matematik olye kaye lòd.

3. **Pwotokòl prè pèmèt** enprent san pèmisyon ak sipè-kolateralizasyon ak to enterè algoritmik.

4. **Yield farming atire likidite** atravè ankourajman token, men dirabilite varye anpil.

5. **DeFi pote risk siyifikatif** soti nan big kontra entelijan, eksplwatasyon ekonomik, ak volatilite mache.

### Tèm Kle

- **TVL**: Valè Total Bloke nan pwotokòl
- **AMM**: Automated Market Maker
- **Pèt Enpèmanan**: Pèt nan founi likidite vs kenbe
- **Flash Loan**: Prè san kolateral ranbouse nan menm tranzaksyon
- **Yield Farming**: Maksimize retou atravè DeFi
- **Liquidity Mining**: Touche token pou founi likidite
- **Faktè Sante**: Rapò ki mezire sekirite prè kont likidite

### Kesyon Revizyon

1. Ki jan yon AMM detèmine pri token?
2. Ki sa ki lakòz pèt enpèmanan e kilè li reyalize?
3. Ki jan flash loans fonksyone e ki ka itilizasyon yo?
4. Ki sa ki fè rannman dirab vs ki pa dirab?
5. Ki kategori prensipal risk DeFi?

### Lekti Siplemantè

- Liv Blan Uniswap V2/V3
- Dokimantasyon Aave
- "How to DeFi" pa CoinGecko
- Rekt.news (analiz eksplwatasyon DeFi)

---

*Chapit Anvan: [Chapit 9: Kriptomonè](chapit09-kriptomonè.md)*

*Pwochen Chapit: [Chapit 11: NFT ak Aktif Dijital](chapit11-nft.md)*
