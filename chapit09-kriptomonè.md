# Kominote TWOKECRYPTO

# Chapit 9: Kriptomonè

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Konprann konsepsyon teknik ak ekonomi Bitcoin
- Konpare diferan achitekti kriptomonè
- Eksplike wòl ak tip stablecoins yo
- Analize Lajan Dijital Bank Santral yo (CBDCs)
- Konprann modèl ekonomik kriptomonè

---

## 9.1 Etid Apwofondi sou Bitcoin

Bitcoin se premye ak pi gwo valè kriptomonè a, li etabli fondasyon pou tout endistri blockchain la.

### Achitekti Bitcoin

```
┌─────────────────────────────────────────────────────────────┐
│                    ACHITEKTI BITCOIN                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  KOUCH REZO                                                  │
│  ├── Pwotokòl P2P gossip                                    │
│  ├── ~17,000+ nè konplè atravè mond lan                     │
│  └── Semans DNS ak nè kodifye pou bootstrap                 │
│                                                              │
│  KOUCH KONSANSIS                                             │
│  ├── Proof of Work (SHA-256)                                │
│  ├── Ajisteman difikilte chak 2016 blòk                     │
│  ├── Tan blòk sib 10 minit                                  │
│  └── Règ chèn ki pi long (plis travay)                      │
│                                                              │
│  KOUCH DONE                                                  │
│  ├── Modèl UTXO pou swiv pwopriyete                         │
│  ├── Pye Merkle pou òganizasyon tranzaksyon                 │
│  └── Antèt blòk ki lye atravè SHA-256                       │
│                                                              │
│  KOUCH APLIKASYON                                            │
│  ├── Bitcoin Script (kontra entelijan limite)               │
│  ├── Sipò milti-siyati                                      │
│  ├── Tranzaksyon ak lè fèmen                                │
│  └── Kouch 2: Lightning Network                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Orè Pwovizyon Bitcoin

```
Orè Halving Bitcoin:

Block Height    Ane     Rekonpans Blòk   Pwovizyon Total
─────────────────────────────────────────────────────
0               2009    50 BTC          0
210,000         2012    25 BTC          10,500,000
420,000         2016    12.5 BTC        15,750,000
630,000         2020    6.25 BTC        18,375,000
840,000         2024    3.125 BTC       19,687,500
...             ...     ...             ...
6,720,000       2140    0 BTC           21,000,000

Grafik Pwovizyon:
                                                    21M ┐
                                              ●●●●●●●●●│
                                        ●●●●●         │
                                  ●●●●●               │
                            ●●●●●                     │
                      ●●●●●                           │
                ●●●●●                                 │
          ●●●●●                                       │
    ●●●●●                                             │
●●●                                                   │
└────────────────────────────────────────────────────►
2009    2016    2024    2032    2040    ...     2140
```

### Amelyorasyon Bitcoin

```
Gwo Mizajou Bitcoin:

┌───────────────────────────────────────────────────────────────┐
│ Ane  │ Mizajou               │ Karakteristik                  │
├──────┼──────────────────────┼─────────────────────────────────┤
│ 2017 │ SegWit (BIP141)      │ • Korekyon malleabilite         │
│      │                      │ • Sistèm pwa blòk               │
│      │                      │ • Pèmèt Lightning Network       │
├──────┼──────────────────────┼─────────────────────────────────┤
│ 2021 │ Taproot (BIP340/341) │ • Siyati Schnorr                │
│      │                      │ • MAST (script konplèks)        │
│      │                      │ • Pi bon vi prive               │
│      │                      │ • Frè pi ba pou multisig        │
├──────┼──────────────────────┼─────────────────────────────────┤
│ TBD  │ Pwopozisyon Avni     │ • Covenants (BIP-119)          │
│      │                      │ • Agregasyon siyati cross-input │
│      │                      │ • Reaktivasyon OP_CAT          │
└──────┴──────────────────────┴─────────────────────────────────┘
```

---

## 9.2 Ethereum ak Altcoins

### Apèsi sou Ethereum

```
┌─────────────────────────────────────────────────────────────┐
│                    APÈSI SOU ETHEREUM                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  OBJEKTIF: Blockchain pwogramasyon / Konpitè mondyal        │
│                                                              │
│  KARAKTERISTIK KLE:                                          │
│  ├── Kontra entelijan Turing-konplè                         │
│  ├── Token ERC-20 (fongib)                                  │
│  ├── NFT ERC-721/1155 (non-fongib)                          │
│  ├── Ekosistèm DeFi                                         │
│  └── Modèl baze sou kont                                    │
│                                                              │
│  EVOLISYON KONSANSIS:                                        │
│  ├── 2015-2022: Proof of Work                               │
│  └── 2022-Kounye a: Proof of Stake (The Merge)              │
│                                                              │
│  PWOVIZYON:                                                  │
│  ├── Pa gen limit fiks                                      │
│  ├── ~120 milyon ETH (2024)                                 │
│  ├── EIP-1559 boule frè baz yo                              │
│  └── Nèt deflasyonè pandan gwo aktivite                     │
│                                                              │
│  FÈY WOUT:                                                   │
│  ├── The Merge ✓ (tranzisyon PoS)                          │
│  ├── The Surge (Sharding, sharding rollup)                 │
│  ├── The Scourge (Atenyasyon MEV)                          │
│  ├── The Verge (Pye Verkle)                                │
│  ├── The Purge (Ekspirasyon eta)                           │
│  └── The Splurge (Amelyorasyon divès)                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Kategori Prensipal Altcoins

```
Taksonomi Kriptomonè:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  PLATFÒM KONTRA ENTELIJAN                                    │
│  ├── Ethereum (ETH) - Pi gwo ekosistèm                      │
│  ├── Solana (SOL) - Gwo kapasite                            │
│  ├── Cardano (ADA) - Apwòch akademik                        │
│  ├── Avalanche (AVAX) - Achitekti subnet                   │
│  ├── Polkadot (DOT) - Entèoperabilite parachain            │
│  └── Near (NEAR) - Sharded, fasil pou itilizatè            │
│                                                              │
│  KONSANTRE SOU PEMAN                                         │
│  ├── Litecoin (LTC) - "Ajan pou lò Bitcoin"                │
│  ├── Bitcoin Cash (BCH) - Blòk pi gwo                       │
│  ├── Nano (XNO) - San frè, enstantane                      │
│  └── Stellar (XLM) - Peman atravè fwontyè                   │
│                                                              │
│  MONNEN PRIVE                                                │
│  ├── Monero (XMR) - Siyati an bag, adrès sekrè             │
│  ├── Zcash (ZEC) - Opsyon vi prive zk-SNARKs               │
│  └── Dash (DASH) - Melanj CoinJoin opsyonèl                │
│                                                              │
│  MEME / KOMINOTE                                             │
│  ├── Dogecoin (DOGE) - Premye meme coin                     │
│  └── Shiba Inu (SHIB) - Token meme baze sou Ethereum       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konparezon Platfòm

```
┌──────────────┬────────────┬────────────┬────────────┬────────────┐
│              │ Bitcoin    │ Ethereum   │ Solana     │ Cardano    │
├──────────────┼────────────┼────────────┼────────────┼────────────┤
│ Lansman      │ 2009       │ 2015       │ 2020       │ 2017       │
│ Konsansis    │ PoW        │ PoS        │ PoH + PoS  │ PoS        │
│ TPS          │ ~7         │ ~15-30     │ ~5,000     │ ~250       │
│ Tan Blòk     │ 10 min     │ 12 sek     │ 400 ms     │ 20 sek     │
│ Kontra Entel.│ Limite     │ Konplè     │ Konplè     │ Konplè     │
│ Lang         │ Script     │ Solidity   │ Rust       │ Plutus     │
│ Modèl        │ UTXO       │ Account    │ Account    │ eUTXO      │
└──────────────┴────────────┴────────────┴────────────┴────────────┘
```

---

## 9.3 Stablecoins

Stablecoins se kriptomonè ki fèt pou kenbe yon valè estab, jeneralman atache ak yon lajan fiat.

### Tip Stablecoins

```
┌─────────────────────────────────────────────────────────────┐
│                   KATEGORI STABLECOIN                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  KOLATERALIZE AK FIAT                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Mekanis: 1:1 sipòte pa fiat nan kont labank         │   │
│  │ Egzanp: USDT (Tether), USDC (Circle)                │   │
│  │ Avantaj: Senp, estab                                │   │
│  │ Dezavantaj: Santralize, bezwen konfyans, risk regilatwa │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  KOLATERALIZE AK KRIPTO                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Mekanis: Sipè-kolateralize pa byen kripto           │   │
│  │ Egzanp: DAI (MakerDAO), LUSD (Liquity)              │   │
│  │ Avantaj: Desantralize, transparan                   │   │
│  │ Dezavantaj: Kapital inefikas, risk likidite         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ALGORITMIK                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Mekanis: Algorit ekspansyon/kontraksyon pwovizyon   │   │
│  │ Egzanp: FRAX (pasyèl), (UST - echwe)                │   │
│  │ Avantaj: Kapab grandi, kapital efikas               │   │
│  │ Dezavantaj: Ka pèdi peg (risk espiral lanmò)       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mekanis MakerDAO / DAI

```
Sistèm Stablecoin DAI:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Itilizatè depoze ETH                                       │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────┐                                            │
│  │   Vault     │ Rapò Kolateralizasyon: 150%+              │
│  │  (CDP)      │ Egzanp: $300 ETH → maks $200 DAI          │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  DAI kreye pou itilizatè                                    │
│                                                              │
│  Si rapò kolateral tonbe anba limit:                        │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────┐                                            │
│  │ Likidite    │ Kolateral vann pou ranbouse DAI           │
│  │             │ + Penalite Likidite (13%)                  │
│  └─────────────┘                                            │
│                                                              │
│  Mekanis Estabilite:                                        │
│  ├── Frè Estabilite (to enterè sou dèt DAI)                │
│  ├── To Ekonomi DAI (ankourajman pou kenbe DAI)            │
│  └── Fèmti Ijans (senaryo ekstrèm)                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mache Stablecoin

```
Top Stablecoins pa Kapitalizasyon Mache (2024):

┌──────────┬────────────────┬──────────────┬───────────────────┐
│ Senbòl   │ Non            │ Kap Mache    │ Tip               │
├──────────┼────────────────┼──────────────┼───────────────────┤
│ USDT     │ Tether         │ ~$83B        │ Sipòte pa Fiat    │
│ USDC     │ USD Coin       │ ~$26B        │ Sipòte pa Fiat    │
│ DAI      │ Dai            │ ~$5B         │ Sipòte pa Kripto  │
│ FDUSD    │ First Digital  │ ~$3B         │ Sipòte pa Fiat    │
│ TUSD     │ TrueUSD        │ ~$2B         │ Sipòte pa Fiat    │
│ FRAX     │ Frax           │ ~$1B         │ Ibrid             │
└──────────┴────────────────┴──────────────┴───────────────────┘
```

---

## 9.4 Lajan Dijital Bank Santral (CBDCs)

CBDCs se fòm dijital lajan fiat ki emèt dirèkteman pa bank santral yo.

### Opsyon Achitekti CBDC

```
┌─────────────────────────────────────────────────────────────┐
│                    ESPEKTI KONSEPSYON CBDC                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  CBDC DETAY                      CBDC ANGWO                 │
│  ├── Pou piblik jeneral          ├── Pou enstitisyon finansye│
│  ├── Ranplase/konplete lajan kach├── Règleman entè-bank     │
│  └── Aksè dirèk bank santral     └── Patisipan limite       │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  BAZE SOU KONT                   BAZE SOU TOKEN             │
│  ├── Lye ak idantite             ├── Enstriman pòtè         │
│  ├── Modèl tradisyonèl           ├── Plis vi prive          │
│  └── Bezwen KYC                  └── Tankou lajan kach      │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  DIRÈK                   ENDIRÈK               IBRID        │
│  ├── Bank santral       ├── Bank kenbe         ├── Reklamasyon│
│  │   kenbe kont         │   kont pou           │   dirèk     │
│  └── Kontwòl total      │   konsomatè          │   sou BS    │
│                         └── Bank opere         └── Enfrastrikti│
│                             sistèm la              prive     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Devlopman CBDC Mondyal

```
Estati CBDC pa Peyi (2024):

┌─────────────────┬────────────────┬──────────────────────────┐
│ Peyi            │ Estati         │ Nòt                      │
├─────────────────┼────────────────┼──────────────────────────┤
│ Lachin          │ Pilòt          │ e-CNY, milyon itilizatè  │
│ Bahamas         │ Lanse          │ Sand Dollar (2020)       │
│ Nigeria         │ Lanse          │ eNaira (2021)            │
│ Jamayik         │ Lanse          │ JAM-DEX (2022)           │
│ UE              │ Devlopman      │ Rechèch Euro Dijital     │
│ USA             │ Rechèch        │ FedNow lanse (pa CBDC)   │
│ UK              │ Rechèch        │ Eksplorasyon Liv Dijital │
│ Lend            │ Pilòt          │ Pilòt e-Rupee            │
│ Brezil          │ Devlopman      │ Drex (Real Dijital)      │
└─────────────────┴────────────────┴──────────────────────────┘

130+ peyi (98% PIB mondyal) ap eksplore CBDCs
```

### CBDC vs Kriptomonè vs Stablecoins

```
┌──────────────────┬──────────────┬──────────────┬──────────────┐
│ Karakteristik    │ CBDC         │ Stablecoin   │ Kripto       │
├──────────────────┼──────────────┼──────────────┼──────────────┤
│ Emetè            │ Bank santral │ Prive        │ Pwotokòl     │
│ Lajan legal      │ Wi           │ Non          │ Varye        │
│ Sipò             │ Gouvènman    │ Aktif/Algo   │ Okenn        │
│ Vi Prive         │ Limite       │ Mwayen       │ Wo           │
│ Pwogramasyon     │ Posib        │ Wi           │ Wi           │
│ Desantralize     │ Non          │ Varye        │ Wi           │
│ Aksè mondyal     │ Non          │ Wi           │ Wi           │
│ Sansir           │ Posib        │ Posib        │ Rezistan     │
└──────────────────┴──────────────┴──────────────┴──────────────┘
```

---

## 9.5 Ekonomi Kriptomonè

### Ekonomi Token (Tokenomics)

```
┌─────────────────────────────────────────────────────────────┐
│                    FAKTÈ TOKENOMICS                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  MEKANIK PWOVIZYON                                           │
│  ├── Pwovizyon total: Fiks (BTC) vs San limit (ETH)        │
│  ├── Orè emisyon: Lineyè, halving, elatriye                │
│  ├── Enflasyon/Deflasyon: Nouvo emisyon vs boule           │
│  └── Sikilasyon vs pwovizyon bloke                         │
│                                                              │
│  MOTÈ DEMANN                                                 │
│  ├── Itilite: Gaz, gouvènans, staking                      │
│  ├── Rezèv valè: Rarete, efè rezo                          │
│  ├── Spekilasyon: Atant apresyasyon pri                    │
│  └── Rannman: Rekonpans staking, rannman DeFi              │
│                                                              │
│  DISTRIBISYON                                                │
│  ├── Lansman jis vs pre-min vs ICO                         │
│  ├── Alokasyon ekip ak vesting                             │
│  ├── Trezò/Fondasyon kenbe                                 │
│  └── Konsantrasyon (analiz balèn)                          │
│                                                              │
│  KAPTIRE VALÈ                                                │
│  ├── Frè tranzaksyon                                        │
│  ├── MEV (Maximal Extractable Value)                       │
│  ├── Revni pwotokòl                                         │
│  └── Rachte ak boule                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Efè Rezo

```
Modèl Efè Rezo:

LWA METCALFE
Valè ∝ n²
Kote n = kantite itilizatè

Egzanp: Rezo ak 1000 itilizatè
Valè: 1000² = 1,000,000 koneksyon posib

           Itilizatè
             │
    Valè     │           ●
             │         ●
             │       ●
             │     ●
             │   ●
             │ ●
             └──────────────────
               Gwosè Rezo

Pandan itilizatè grandi lineyèman, valè grandi eksponansyèlman
(Eksplike efè rezo nan adopsyon kripto)
```

### Sik Mache

```
Sik Mache Kriptomonè:

                                    ● Efori
                                   /│\  "Fwa sa a se diferan"
                                  / │ \
                                 /  │  \
                    Antouzyasm ●   │   ● Anksyete
                              /    │    \
                             /     │     \
              Optimis       /      │      \  Refize
                    ●      /       │       ●
                   / \    /        │        \
                  /   \  /         │         \
           Espwa ●     ●/           │          ● Laperèz
               /                   │           \
              /                    │            \
    Mefyans  ●                     │             ● Kapitilasyon
            /                      │              \
           /                       │               \
          ●                        │                ● Depresyon
                                   │
    ─────────────────────────────────────────────────────────►
                               Tan

    Longè Sik Aproksimatif: 4 ane (aliyen ak halving Bitcoin)
```

---

## 9.6 Rezime Chapit

### Pwen Kle yo

1. **Bitcoin rete kriptomonè fondamantal** ak pwovizyon fiks li, konsansis proof of work, ak adopsyon enstitisyonèl k ap grandi.

2. **Ethereum ak altcoins sèvi diferan objektif**—soti nan platfòm kontra entelijan rive nan lajan ki konsantre sou vi prive rive nan sistèm peman gwo kapasite.

3. **Stablecoins konekte finans tradisyonèl ak kripto**, ak diferan modèl ki ofri konpwomi ant desantralizasyon, efikasite kapital, ak estabilite.

4. **CBDCs reprezante repons gouvènman** ak kriptomonè, ki ofri fiat dijital men ak diferan chwa konsepsyon konsènan vi prive ak kontwòl.

5. **Ekonomi kriptomonè** enplike entèaksyon konplèks mekanik pwovizyon, motè demann, efè rezo, ak sikoloji mache.

### Tèm Kle

- **Halving**: Rediksyon nan rekonpans blòk (Bitcoin chak 210,000 blòk)
- **Stablecoin**: Kriptomonè atache ak aktif estab
- **CBDC**: Lajan Dijital Bank Santral
- **Tokenomics**: Konsepsyon ekonomik kriptomonè
- **Kolateralizasyon**: Aktif ki sipòte yon stablecoin
- **Efè Rezo**: Ogmantasyon valè ak kwasans itilizatè

### Kesyon Revizyon

1. Ki jan halving Bitcoin afekte koub pwovizyon li?
2. Ki konpwomi ant diferan tip stablecoin?
3. Ki jan CBDCs diferan de kriptomonè desantralize?
4. Ki faktè ki kondui demann kriptomonè?
5. Ki jan efè rezo aplike nan adopsyon kriptomonè?

### Lekti Siplemantè

- Liv Blan Bitcoin (Nakamoto, 2008)
- Liv Blan Ethereum (Buterin, 2014)
- Dokimantasyon MakerDAO
- Rapò BIS sou CBDCs

---

*Chapit Anvan: [Chapit 8: Achitekti Rezo](../pati2-apwofondisman-teknik/chapit08-achitekti-rezo.md)*

*Pwochen Chapit: [Chapit 10: Finans Desantralize (DeFi)](chapit10-defi.md)*
