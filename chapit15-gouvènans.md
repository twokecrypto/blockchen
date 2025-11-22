# Kominote TWOKECRYPTO

# Chapit 15: Gouvènans ak Règlemantasyon

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Konprann diferan modèl gouvènans blokchen
- Eksplike mekanis gouvènans on-chain ak off-chain
- Dekri kijan DAO yo fonksyone ak estati legal yo
- Navige peyizaj regilasyon global la
- Idantifye konsiderasyon konformite kle yo

---

## 15.1 Gouvènans On-chain

### Apèsi sou Gouvènans On-chain

```
┌─────────────────────────────────────────────────────────────┐
│                GOUVÈNANS ON-CHAIN                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Definisyon: Règ pwotokòl chanje atravè                     │
│  vòt detantè token ki egzekite otomatikman sou chèn         │
│                                                              │
│  Pwosesis:                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 1. Pwopozisyon soumèt (ak depo token)               │   │
│  │           │                                          │   │
│  │           ▼                                          │   │
│  │ 2. Peryòd diskisyon                                 │   │
│  │           │                                          │   │
│  │           ▼                                          │   │
│  │ 3. Peryòd vòt (pwa pa token)                        │   │
│  │           │                                          │   │
│  │           ▼                                          │   │
│  │ 4. Si pase: Egzekisyon otomatik                     │   │
│  │    (oswa reta timelock)                             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Avantaj:                                                    │
│  ├── Transparan epi oditab                                 │
│  ├── Egzekisyon garanti                                    │
│  ├── Redui frè kowòdinasyon                                │
│  └── Pwosesis desizyonèl fòmèl                             │
│                                                              │
│  Dezavantaj:                                                 │
│  ├── Ploutokrasi (richès = pouvwa)                         │
│  ├── Patisipasyon votè fèb                                 │
│  ├── Atak gouvènans posib                                  │
│  └── Lan pou desizyon ijan                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mekanis Vòt

```
Sistèm Vòt Gouvènans:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  VÒT PPA PA TOKEN                                            │
│  ├── 1 token = 1 vòt                                       │
│  ├── Senp epi komen                                        │
│  └── Pwoblèm: Dominasyon balèn                             │
│                                                              │
│  VÒT KADRATIK                                                │
│  ├── Pri N vòt = N² token                                  │
│  ├── Redui enflyans balèn                                  │
│  ├── 100 vòt koute 10,000 token vs 100                    │
│  └── Pwoblèm: Atak Sybil (separe nan anpil bous)          │
│                                                              │
│  VÒT KONVIKSYON                                              │
│  ├── Pwa vòt grandi ak tan                                 │
│  ├── Rekonpans konviksyon alontèm                          │
│  └── Vòt kontinyèl, pa peryòd fiks                         │
│                                                              │
│  DELEGASYON                                                  │
│  ├── Delege vòt bay reprezantan                            │
│  ├── Ogmante patisipasyon                                  │
│  ├── Ka retire delegasyon nenpòt ki lè                     │
│  └── Itilize: Compound, Uniswap, ENS                       │
│                                                              │
│  GOUVÈNANS OPTIMIS                                           │
│  ├── Pwopozisyon pase sof si konteste                      │
│  ├── Pi rapid pou chanjman ki pa kontovèsyal               │
│  └── Peryòd kontestasyon pou objeksyon                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Egzanp Gouvènans On-chain

```
Konparezon Gouvènans Pwotokòl:

┌────────────────┬────────────────────────────────────────────┐
│ Pwotokòl       │ Modèl Gouvènans                            │
├────────────────┼────────────────────────────────────────────┤
│ Compound       │ • Vòt token COMP                           │
│                │ • 2 jou vòt, 2 jou timelock               │
│                │ • Delegasyon sipòte                        │
│                │ • ~65,000 COMP pou pwopoze                │
├────────────────┼────────────────────────────────────────────┤
│ Uniswap        │ • Vòt token UNI                            │
│                │ • Peryòd vòt 7 jou                         │
│                │ • Timelock 2 jou                           │
│                │ • Delegasyon atravè Snapshot + on-chain   │
├────────────────┼────────────────────────────────────────────┤
│ MakerDAO       │ • Vòt token MKR                            │
│                │ • Vòt egzekitif pou chanjman              │
│                │ • Modil Sekirite Gouvènans (reta)         │
│                │ • Fèmti ijans posib                        │
├────────────────┼────────────────────────────────────────────┤
│ Tezos          │ • Entegre nan pwotokòl                     │
│                │ • Boulanjè vote                            │
│                │ • Oto-mizeajou si pase                     │
│                │ • Amannman on-chain                        │
└────────────────┴────────────────────────────────────────────┘
```

---

## 15.2 Gouvènans Off-chain

### Modèl Gouvènans Off-chain

```
┌─────────────────────────────────────────────────────────────┐
│                  GOUVÈNANS OFF-CHAIN                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Definisyon: Desizyon pran atravè konsansis sosyal          │
│  andeyò pwotokòl blokchen an menm                           │
│                                                              │
│  Modèl Bitkwen:                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • BIP (Pwopozisyon Amelyorasyon Bitkwen)            │   │
│  │ • Diskisyon lis kourye                              │   │
│  │ • Konsansis aproksimatif devlopè                    │   │
│  │ • Siyalizasyon minè                                 │   │
│  │ • Soft fork aktive pa itilizatè (UASF)             │   │
│  │ • Pa gen mekanis vòt fòmèl                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Modèl Eteryòm:                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • EIP (Pwopozisyon Amelyorasyon Eteryòm)            │   │
│  │ • Apèl AllCoreDevs                                  │   │
│  │ • Fowòm kominotè (Ethresear.ch)                    │   │
│  │ • Konsansis aproksimatif devlopè prensipal         │   │
│  │ • Konsiderasyon divèsite kliyan                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Gwoup Pati Enterese:                                        │
│  ├── Devlopè prensipal (ekri kòd)                          │
│  ├── Operatè nè (kouri lojisyèl)                           │
│  ├── Minè/Validatè (pwodui blòk)                           │
│  ├── Itilizatè (tranzaksyone sou rezo)                     │
│  └── Detantè token (pòsyon ekonomik)                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Siyal ak Santiman

```
Mekanis Siyalizasyon Off-chain:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  VÒT SNAPSHOT                                                │
│  ├── Vòt off-chain (pa gaz)                                │
│  ├── Balans token nan snapshot detèmine vòt                │
│  ├── Rezilta pa egzekite otomatikman                       │
│  └── Lajman itilize pou tcheke santiman                    │
│                                                              │
│  DISKISYON FOWÒM                                             │
│  ├── Fowòm Discourse                                       │
│  ├── Diskisyon GitHub                                      │
│  ├── Sondaj Discord/Telegram                               │
│  └── Verifikasyon tanperati                                │
│                                                              │
│  SIYALIZASYON MINÈ/VALIDATÈ                                  │
│  ├── Bit vèsyon blòk                                       │
│  ├── Mesaj Coinbase                                        │
│  └── Endike preparasyon pou mizeajou                       │
│                                                              │
│  FUTARCHY                                                    │
│  ├── Gouvènans ki baze sou mache prediksyon                │
│  ├── Parye sou rezilta pwopozisyon                         │
│  ├── Pri mache = rezilta atann                             │
│  └── Eksperimantal, pa lajman adopte                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 15.3 Òganizasyon Otonòm Desantralize (DAO)

### Estrikti DAO

```
Achitekti DAO:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    MANM DAO                         │   │
│  │              (Detantè Token/NFT)                    │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                 │
│                           │ Vote                            │
│                           ▼                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │               MODIL GOUVÈNANS                       │   │
│  │  • Kreyasyon pwopozisyon                            │   │
│  │  • Mekanis vòt                                      │   │
│  │  • Egzijans kowòm                                   │   │
│  │  • Lojik egzekisyon                                 │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                 │
│                           │ Egzekite                        │
│                           ▼                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    TREZÒ                            │   │
│  │  • Kontwole pa multisig oswa gouvènans             │   │
│  │  • Kenbe aset DAO                                  │   │
│  │  • Finanse pwopozisyon apwouve                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Tip DAO:                                                    │
│  ├── DAO Pwotokòl (gouvène pwotokòl DeFi)                  │
│  ├── DAO Envestisman (envestisman kolektif)                │
│  ├── DAO Sibvansyon (finanse byen piblik)                  │
│  ├── DAO Sosyal (manmchip kominote)                        │
│  └── DAO Koleksyonè (akeri aset)                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Zouti DAO

```
Pile Enfrastrikti DAO:

┌────────────────┬────────────────────────────────────────────┐
│ Kategori       │ Zouti                                      │
├────────────────┼────────────────────────────────────────────┤
│ Kad            │ • Governor (OpenZeppelin)                  │
│ Gouvènans      │ • Compound Governor                        │
│                │ • Moloch                                   │
│                │ • Aragon                                   │
├────────────────┼────────────────────────────────────────────┤
│ Vòt            │ • Snapshot (off-chain)                     │
│                │ • Tally (tablo bò on-chain)               │
│                │ • Boardroom                               │
├────────────────┼────────────────────────────────────────────┤
│ Trezò          │ • Gnosis Safe (multisig)                  │
│                │ • Llama (jesyon trezò)                    │
│                │ • Parcel (peman)                          │
├────────────────┼────────────────────────────────────────────┤
│ Kominikasyon   │ • Discord                                  │
│                │ • Fowòm Discourse                          │
│                │ • Commonwealth                            │
├────────────────┼────────────────────────────────────────────┤
│ Kowòdinasyon   │ • Coordinape (rekonpans)                  │
│                │ • Dework (travay)                         │
│                │ • Guild.xyz (kontwòl ak token)            │
└────────────────┴────────────────────────────────────────────┘
```

### Konsiderasyon Legal DAO

```
Estati Legal DAO:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  DEFI LEGAL LA                                               │
│  ├── DAO pa kadre ak kategori legal tradisyonèl            │
│  ├── Pa gen antite santral pou kenbe responsab             │
│  ├── Manm potansyèlman responsab ansanm                    │
│  └── Varye dramatikman pa jiridiksyon                      │
│                                                              │
│  OPSYON ANVLÒP LEGAL                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ DAO LLC Wyoming                                     │   │
│  │ • Premye eta ameriken ki rekonèt DAO               │   │
│  │ • Responsabilite limite pou manm                   │   │
│  │ • Dwe anrejistre nan eta                           │   │
│  │                                                      │   │
│  │ DAO LLC Marshall Islands                           │   │
│  │ • Estrikti DAO san pwofi                           │   │
│  │ • Rekonesans entènasyonal                          │   │
│  │                                                      │   │
│  │ Asosyasyon Swis                                    │   │
│  │ • Itilize pa anpil pwotokòl DeFi                   │   │
│  │ • Estrikti ki baze sou manm                        │   │
│  │                                                      │   │
│  │ Fondasyon Cayman                                   │   │
│  │ • Pa gen aksyonè ni manm                           │   │
│  │ • Sipèvize pa direktè                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  RISK DAO PA ENKÒPORE                                        │
│  ├── Patenarya jeneral pa defo                             │
│  ├── Responsabilite ansanm ak endividyèl                   │
│  ├── Pa ka kenbe pwopriyete                                │
│  └── Pa ka antre nan kontra                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 15.4 Peyizaj Regilasyon

### Apwòch Regilasyon Global

```
Espèk Regilasyon:

RESTRIKTIF ◄──────────────────────────────────────► PÈMISIF

Lachin       Etazini       UE           Singapour    Swis
(Entèdi)   (Ap Evolye)   (MiCA)       (Lisans)     (Gidans)
  │           │           │             │              │
  ▼           ▼           ▼             ▼              ▼
┌─────┐   ┌─────┐    ┌──────┐      ┌───────┐     ┌────────┐
│Crypto│   │SEC/ │    │Kad   │      │Kad    │     │Vale   │
│entèdi│   │CFTC │    │crypto│      │klè    │     │Crypto │
│      │   │batay│    │inifye│      │       │     │pyonye │
│      │   │teren│    │      │      │       │     │       │
└─────┘   └─────┘    └──────┘      └───────┘     └────────┘

Kesyon Regilasyon Kle:
├── Èske se yon sekirite? (Etazini: Tès Howey)
├── Èske se yon komodite?
├── Èske se lajan?
├── Egzijans AML/KYC?
└── Tretman taks?
```

### Kad Regilasyon Prensipal yo

```
┌────────────────────────────────────────────────────────────────┐
│                    RÈGLEMAN KLE                                 │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ETAZINI                                                        │
│  ├── SEC: Ranfòsman sekirite                                   │
│  │   └── Tès Howey pou klasifikasyon sekirite                 │
│  ├── CFTC: Komodite (Bitkwen, Eteryòm)                        │
│  ├── FinCEN: Egzijans AML/KYC                                 │
│  ├── IRS: Rapò taks (tretman kòm pwopriyete)                  │
│  └── Lwa eta: Lisans transmisyon lajan                         │
│                                                                 │
│  INYON EWOPEYÈN (MiCA)                                         │
│  ├── Règleman Mache nan Aktif Crypto                          │
│  ├── Kad konplè (an vigè 2024)                                │
│  ├── Egzijans rezèv stablecoin                                │
│  ├── Egzijans lisans echanj                                   │
│  └── NFT ak DeFi lajman ekskli                                │
│                                                                 │
│  WAYÒM INI                                                      │
│  ├── Anrejistreman FCA pou biznis crypto                      │
│  ├── Restriksyon piblisite                                    │
│  └── Fokis sou pwoteksyon konsomatè                           │
│                                                                 │
│  SINGAPOUR                                                      │
│  ├── Lwa sou Sèvis Peman                                      │
│  ├── Kad lisans klè                                           │
│  └── Repitasyon "zanmi crypto"                                │
│                                                                 │
│  JAPON                                                          │
│  ├── Bonè nan regilasyon (2017)                               │
│  ├── Echanj ki gen lisans                                     │
│  └── Òganizasyon oto-regilasyon                               │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 15.5 Konsiderasyon Konformite

### Egzijans AML/KYC

```
Konformite Kont Blanchisman Lajan:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  KONNEN KLIYAN OU (KYC)                                      │
│  ├── Verifikasyon idantite                                  │
│  │   ├── Pyès idantite gouvènman                           │
│  │   ├── Prèv adrès                                        │
│  │   └── Verifikasyon prezans vivan                        │
│  ├── Dilijan rezonab kliyan (CDD)                          │
│  ├── Dilijan rezonab amelyore pou gwo risk                 │
│  └── Siveyans kontinyèl                                    │
│                                                              │
│  SIVEYANS TRANZAKSYON                                        │
│  ├── Filtre kont lis sanksyon (OFAC, UE, ONU)              │
│  ├── Make aktivite sispèk                                  │
│  ├── Rapò gwo tranzaksyon                                  │
│  └── Analiz chèn pou sous fon                              │
│                                                              │
│  RÈG VWAYAJ                                                  │
│  ├── Pataje enfò kliyan ant VASP                           │
│  ├── Tranzaksyon pi wo pase limit (~$3000)                 │
│  ├── Detay orijinè ak benefisyè                            │
│  └── Defi: Bous ki pa kistodyal                            │
│                                                              │
│  RAPÒ                                                        │
│  ├── Rapò Aktivite Sispèk (SAR)                            │
│  ├── Rapò Tranzaksyon Lajan                                │
│  └── Deklarasyon regilatè                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Defi Konformite DeFi

```
Defi Regilasyon DeFi:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  KESYON DESANTRALIZASYON AN                                  │
│                                                              │
│  Modèl Tradisyonèl:                                          │
│  Kliyan ──► Entèmedyè Regilye ──► Sèvis                     │
│               (responsabilite klè)                          │
│                                                              │
│  Modèl DeFi:                                                 │
│  Itilizatè ──► Smart Contract ──► Sèvis                     │
│               (pa gen entèmedyè)                            │
│                                                              │
│  KIYÈS KI RESPONSAB?                                         │
│  ├── Devlopè pwotokòl?                                     │
│  │   └── Defans "jis ekri kòd" ap febli                    │
│  ├── Detantè token DAO?                                    │
│  │   └── Ka konsidere kòm patenarya jeneral                │
│  ├── Operatè frontend?                                     │
│  │   └── De pli zan pli vize pou konformite                │
│  └── Itilizatè endividyèl?                                 │
│      └── Modèl responsabilite pèsonèl                      │
│                                                              │
│  APWÒCH KI AP PARÈT                                          │
│  ├── Pwil ki gen pèmisyon (itilizatè KYC sèlman)           │
│  ├── Kouch konformite anlè DeFi                            │
│  ├── DeFi enstitisyonèl (Aave Arc)                         │
│  └── Geofencing (bloke jiridiksyon restrenn)               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konformite Taks

```
Taksasyon Kriptomonè:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  EVÈNMAN TAKSAB (varye pa jiridiksyon)                      │
│  ├── Vann crypto pou lajan fiat                            │
│  ├── Echanj crypto pou crypto                              │
│  ├── Itilize crypto pou acha                               │
│  ├── Resevwa kòm peman/revni                               │
│  ├── Rekonpans mineji/staking                              │
│  ├── Airdrops (varye)                                      │
│  └── Randman DeFi                                          │
│                                                              │
│  PA TAKSAB (jeneralman)                                     │
│  ├── Achte epi kenbe                                       │
│  ├── Transfere ant pwòp bous                               │
│  ├── Fè don (ka jwenn dediksyon)                           │
│  └── Kado (anba limit)                                     │
│                                                              │
│  METÒD BAZ PRI                                               │
│  ├── FIFO (Premye Antre, Premye Sòti)                      │
│  ├── LIFO (Dènye Antre, Premye Sòti)                       │
│  ├── Idantifikasyon espesifik                              │
│  └── Pri mwayèn                                            │
│                                                              │
│  DEFI RAPÒ                                                   │
│  ├── Konpleksite DeFi                                      │
│  ├── Tranzaksyon ant chèn                                  │
│  ├── Token anvlope                                         │
│  ├── NFT                                                   │
│  └── Tretman pèt enpèmanan pa klè                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 15.6 Rezime Chapit

### Pwen Kle yo

1. **Gouvènans on-chain** pèmèt pran desizyon transparan ak otomatik men li riske ploutokrasi ak patisipasyon fèb.

2. **Gouvènans off-chain** atravè konsansis sosyal rete enpòtan pou gwo chanjman pwotokòl nan Bitkwen ak Eteryòm.

3. **DAO yo bay nouvo estrikti òganizasyonèl** men yo fè fas ak ensètitid legal epi mande konsiderasyon atantif sou responsabilite.

4. **Apwòch regilasyon varye globalman**, soti nan entèdiksyon total rive nan kad konplè tankou MiCA.

5. **Egzijans konformite ap evolye** rapidman, ak DeFi ki prezante defi patikilye pou kad tradisyonèl yo.

### Tèm Kle yo

- **Gouvènans On-chain**: Chanjman pwotokòl atravè vòt token
- **Gouvènans Off-chain**: Konsansis sosyal andeyò pwotokòl
- **DAO**: Òganizasyon Otonòm Desantralize
- **MiCA**: Règleman Mache nan Aktif Crypto Inyon Ewopeyèn
- **KYC**: Konnen Kliyan Ou
- **AML**: Kont Blanchisman Lajan
- **Règ Vwayaj**: Egzijans pataj enfòmasyon ant VASP yo

### Kesyon Revizyon

1. Konpare konpwomi gouvènans on-chain ak off-chain.
2. Ki risk legal nan patisipe nan yon DAO ki pa enkòpore?
3. Kijan kad MiCA Inyon Ewopeyèn nan abòde regilasyon crypto?
4. Poukisa DeFi difisil patikiliyèman pou konformite regilasyon?
5. Ki sa ki fè yon kriptomonè yon sekirite anba lwa ameriken?

### Lekti Siplemantè

- Gid Regilasyon Crypto a16z
- Tèks Règleman MiCA Inyon Ewopeyèn
- Lejislasyon DAO Wyoming
- Gid FATF sou Aktif Vityèl

---

*Chapit Anvan: [Chapit 14: Konfidansyalite ak Sekirite](chapit14-konfidansyalite-sekirite.md)*

*Pwochen Chapit: [Chapit 16: Lavni Blokchen](chapit16-lavni.md)*
