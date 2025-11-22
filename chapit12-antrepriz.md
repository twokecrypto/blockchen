# Kominote TWOKECRYPTO

# Chapit 12: Blockchain Antrepriz

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Distenge ant blockchain prive ak piblik
- Konprann ekosistèm framework Hyperledger
- Analize aplikasyon blockchain chenn apwovizyonman
- Eksplore aplikasyon blockchain swen sante
- Konprann ka itilizasyon gouvènman ak idantite

---

## 12.1 Blockchain Prive vs Piblik

### Konparezon Tip Blockchain

```
┌─────────────────────────────────────────────────────────────┐
│                   TIP BLOCKCHAIN                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  BLOCKCHAIN PIBLIK                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Nenpòt moun ka rantre ak patisipe                 │   │
│  │ • Konplètman desantralize                           │   │
│  │ • Tranzaksyon transparan                            │   │
│  │ • Ankourajman kriptomonè                            │   │
│  │ • Gwo sekirite atravè desantralizasyon              │   │
│  │ • Egzanp: Bitcoin, Ethereum                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  BLOCKCHAIN PRIVE                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Aksè ak pèmisyon                                  │   │
│  │ • Yon sèl òganizasyon kontwole                      │   │
│  │ • Kapasite pi wo posib                              │   │
│  │ • Pa bezwen kriptomonè                              │   │
│  │ • Mwens sekirite desantralize                       │   │
│  │ • Egzanp: Chèn antrepriz entèn                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  BLOCKCHAIN KONSÒSYÒM                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Plizyè òganizasyon patisipe                       │   │
│  │ • Gouvènans pataje                                  │   │
│  │ • Validatè pre-seleksyone                           │   │
│  │ • Balans vi prive ak konfyans                       │   │
│  │ • Egzanp: R3 Corda, Hyperledger                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konparezon Detaye

```
┌──────────────────┬───────────────┬───────────────┬───────────────┐
│ Karakteristik    │ Piblik        │ Prive         │ Konsòsyòm     │
├──────────────────┼───────────────┼───────────────┼───────────────┤
│ Aksè             │ Ouvè          │ Restrenn      │ Restrenn      │
│ Patisipan        │ Nenpòt moun   │ Yon òg        │ Plizyè òg     │
│ Konsansis        │ PoW/PoS       │ PBFT/Raft     │ PBFT/Vòt      │
│ Vitès            │ Pi dousman    │ Rapid         │ Rapid         │
│ Evolitvite       │ Limite        │ Wo            │ Wo            │
│ Vi Prive         │ Ba            │ Wo            │ Konfigirab    │
│ Imutabilite      │ Trè wo        │ Modifyab      │ Wo            │
│ Modèl konfyans   │ San konfyans  │ Admin konfyan │ Semi-konfyan  │
│ Itilizasyon enèji│ Wo (PoW)      │ Ba            │ Ba            │
│ Token obligatwa  │ Wi            │ Non           │ Opsyonèl      │
│ Gouvènans        │ Sou chèn      │ Santral       │ Pataje        │
└──────────────────┴───────────────┴───────────────┴───────────────┘
```

### Kilè pou Itilize Chak Tip

```
Kad Desizyon:

┌─────────────────────────────────────────────────────────────┐
│  Itilize BLOCKCHAIN PIBLIK lè:                               │
│  ├── Bezwen transparans maksimòm                            │
│  ├── Patisipan pa fè youn lòt konfyans                     │
│  ├── Vle rezistans kont sansir                             │
│  ├── Ap bati aplikasyon finansye ouvè                      │
│  └── Tokenizasyon se nwayo modèl la                        │
│                                                              │
│  Itilize BLOCKCHAIN PRIVE lè:                                │
│  ├── Yon sèl òganizasyon bezwen tras odit                  │
│  ├── Bezwen gwo kapasite tranzaksyon                       │
│  ├── Egzijans vi prive done strik                          │
│  ├── Konfòmite regilatwa bezwen kontwòl                    │
│  └── Otomatizasyon pwosesis entèn                          │
│                                                              │
│  Itilize BLOCKCHAIN KONSÒSYÒM lè:                            │
│  ├── Plizyè òganizasyon bezwen done pataje                 │
│  ├── Bezwen estanda nan nivo endistri                      │
│  ├── Konfyans egziste men verifikasyon vle                 │
│  ├── Bezwen balans vi prive ak transparans                 │
│  └── Pwosesis ant òganizasyon                              │
│                                                              │
│  PA itilize blockchain lè:                                   │
│  ├── Yon sèl pati kontwole tout done                       │
│  ├── Baz done tradisyonèl sifi                             │
│  ├── Pèfòmans wo kritik                                    │
│  ├── Done bezwen modifikasyon/sipresyon souvan             │
│  └── Pa gen bezwen verifikasyon milti-pati                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 12.2 Framework Hyperledger

### Ekosistèm Hyperledger

```
┌─────────────────────────────────────────────────────────────┐
│                   PWOJÈ HYPERLEDGER                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  REJIS DISTRIBYE                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Hyperledger Fabric                                   │   │
│  │ ├── Blockchain antrepriz ki pi adopte               │   │
│  │ ├── Achitekti modilè                                │   │
│  │ ├── Konsansis konektab                              │   │
│  │ └── Kanal prive pou konfidansyalite                │   │
│  │                                                      │   │
│  │ Hyperledger Besu                                     │   │
│  │ ├── Konpatib ak Ethereum                            │   │
│  │ ├── Rezo piblik ak prive                            │   │
│  │ └── Karakteristik antrepriz                         │   │
│  │                                                      │   │
│  │ Hyperledger Iroha                                    │   │
│  │ ├── Senp, fasil pou itilize                         │   │
│  │ ├── Konsepsyon mobil-premye                         │   │
│  │ └── Kòmand entegre pou operasyon komen              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ZOUTI                                                       │
│  ├── Hyperledger Caliper - Benchmarking                    │
│  ├── Hyperledger Cello - Jesyon deplwaman                  │
│  └── Hyperledger Explorer - Eksploratè blòk               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Achitekti Hyperledger Fabric

```
Achitekti Rezo Fabric:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌──────────────────┐    ┌──────────────────┐              │
│  │   Òganizasyon A   │    │   Òganizasyon B   │              │
│  │  ┌────────────┐  │    │  ┌────────────┐  │              │
│  │  │  Pè 0      │  │    │  │  Pè 0      │  │              │
│  │  │  Pè 1      │  │    │  │  Pè 1      │  │              │
│  │  │  CA        │  │    │  │  CA        │  │              │
│  │  └────────────┘  │    │  └────────────┘  │              │
│  └────────┬─────────┘    └────────┬─────────┘              │
│           │                       │                         │
│           └───────────┬───────────┘                         │
│                       │                                     │
│              ┌────────┴────────┐                           │
│              │    Kanal        │                           │
│              │  (Sou-rezo      │                           │
│              │   Prive)        │                           │
│              └────────┬────────┘                           │
│                       │                                     │
│              ┌────────┴────────┐                           │
│              │  Sèvis          │                           │
│              │  Lòd            │                           │
│              │  (Raft/BFT)     │                           │
│              └─────────────────┘                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Konpozan Kle:
├── Pè: Kenbe rejis ak egzekite chaincode
├── Orderer: Mete tranzaksyon nan lòd nan blòk
├── CA: Otorite Sètifika pou idantite
├── Kanal: Chemen kominikasyon prive
└── Chaincode: Kontra entelijan (Go, JavaScript, Java)
```

### Fliks Tranzaksyon Fabric

```
Sik Lavi Tranzaksyon:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  1. PWOPOZISYON                                              │
│     Kliyan ──► Pè Andòsè                                    │
│     "Egzekite tranzaksyon sa a"                             │
│                                                              │
│  2. ANDÒSMAN                                                 │
│     Pè yo egzekite chaincode                                │
│     Pè yo siyen rezilta (andòsman)                          │
│     Retounen bay kliyan                                     │
│                                                              │
│  3. SOUMISYON                                                │
│     Kliyan kolekte andòsman                                 │
│     Kliyan ──► Sèvis Lòd                                    │
│     "Mete nan blòk"                                         │
│                                                              │
│  4. MISE AN LÒD                                              │
│     Orderer kreye blòk                                      │
│     Blòk distribye bay tout pè                             │
│                                                              │
│  5. VALIDASYON                                               │
│     Chak pè valide:                                         │
│     ├── Politik andòsman satisfè?                          │
│     ├── Ansanm lekti/ekri toujou valid?                    │
│     └── Bon vèsyon chaincode?                              │
│                                                              │
│  6. ANGAJMAN                                                 │
│     Tranzaksyon valid aplike nan rejis                     │
│     Tranzaksyon envalid make kòm echwe                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 12.3 Jesyon Chenn Apwovizyonman

### Defi Chenn Apwovizyonman

```
Pwoblèm Chenn Apwovizyonman Tradisyonèl:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  VIZIBILITE                                                  │
│  ├── Done fragmante atravè pati yo                         │
│  ├── Swivi manyèl, dokiman papye                           │
│  └── Difisil pou trase orijin pwodui                       │
│                                                              │
│  KONFYANS                                                    │
│  ├── Pwodui kontrefè (~$500B chak ane)                     │
│  ├── Frod dokiman                                           │
│  └── Diskisyon ant pati yo                                 │
│                                                              │
│  EFIKASITE                                                   │
│  ├── Reta akòz pwosesis manyèl                             │
│  ├── Kou rekonsilyasyon                                    │
│  └── Otomatizasyon limite                                  │
│                                                              │
│  KONFÒMITE                                                   │
│  ├── Egzijans regilatwa konplèks                           │
│  ├── Twou nan tras odit                                    │
│  └── Difikilte jesyon rapèl                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Solisyon Blockchain

```
Achitekti Blockchain Chenn Apwovizyonman:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Matyè         Manifaktirye     Distribitè     Detayan      │
│  Premyè                                                      │
│     │               │              │             │           │
│     ▼               ▼              ▼             ▼           │
│  ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐        │
│  │Nè 1 │      │Nè 2 │      │Nè 3 │      │Nè 4 │        │
│  └──┬───┘      └──┬───┘      └──┬───┘      └──┬───┘        │
│     │             │             │             │              │
│     └─────────────┴──────┬──────┴─────────────┘              │
│                          │                                   │
│                 ┌────────┴────────┐                         │
│                 │   BLOCKCHAIN    │                         │
│                 │                 │                         │
│                 │ • Anrejistreman │                         │
│                 │   imutab        │                         │
│                 │ • Vizibilite    │                         │
│                 │   pataje        │                         │
│                 │ • Kontra        │                         │
│                 │   entelijan     │                         │
│                 └─────────────────┘                         │
│                                                              │
│  Chak transfè anrejistre:                                   │
│  ├── ID Pwodui                                             │
│  ├── Timestamp                                              │
│  ├── Lokalizasyon                                           │
│  ├── Kondisyon (tanperati, elatriye)                       │
│  ├── Sètifika/dokiman                                      │
│  └── Siyati dijital                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Aplikasyon Reyèl

```
Egzanp Blockchain Chenn Apwovizyonman:

┌────────────────┬────────────────────────────────────────────┐
│ Pwojè          │ Deskripsyon                                │
├────────────────┼────────────────────────────────────────────┤
│ IBM Food Trust │ • Walmart, Nestlé, Dole patisipan         │
│                │ • Trasabilite manje                        │
│                │ • Redui tan tras de 7 jou a 2 segonn      │
├────────────────┼────────────────────────────────────────────┤
│ TradeLens      │ • Platfòm chajman Maersk + IBM            │
│                │ • Dokimantasyon chajman osean              │
│                │ • Sispann 2022 (defi adopsyon)            │
├────────────────┼────────────────────────────────────────────┤
│ De Beers       │ • Swivi dyaman depi min rive nan detay    │
│ (Tracr)        │ • Asire sètifikasyon san konfli           │
├────────────────┼────────────────────────────────────────────┤
│ VeChain        │ • Blockchain piblik pou chenn apwovizyonman│
│                │ • Itilize pa Walmart China, BMW            │
│                │ • Entegrasyon NFC/QR code                  │
├────────────────┼────────────────────────────────────────────┤
│ Everledger     │ • Pwovenans dyaman, diven, atizay         │
│                │ • 2M+ dyaman trase                         │
└────────────────┴────────────────────────────────────────────┘
```

---

## 12.4 Aplikasyon Swen Sante

### Ka Itilizasyon Blockchain Swen Sante

```
┌─────────────────────────────────────────────────────────────┐
│               APLIKASYON BLOCKCHAIN SWEN SANTE               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  DOSYE MEDIKAL                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Dosye sante kontwole pa pasyan                    │   │
│  │ • Entèoperabilite ant fournisè                      │   │
│  │ • Pataj sekirize ak konsantman                      │   │
│  │ • Tras odit aksè                                    │   │
│  │ • Defi: Konfòmite HIPAA                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  CHENN APWOVIZYONMAN MEDIKAMAN                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Swiv medikaman depi manifaktirye rive pasyan     │   │
│  │ • Anpeche medikaman kontrefè (10%+ mondyalman)     │   │
│  │ • Siveyans tanperati                                │   │
│  │ • Jesyon rapèl                                      │   │
│  │ • Konfòmite US FDA DSCSA                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ESYE KLINIK                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Done esye imutab                                  │   │
│  │ • Swivi konsantman pasyan                           │   │
│  │ • Entegrite rezilta                                 │   │
│  │ • Soumisyon regilatwa                               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  KALIFIKASYON                                                │
│  ├── Kalifikasyon fournisè swen sante                      │
│  ├── Verifikasyon lisans                                   │
│  └── Swivi edikasyon kontinye                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Achitekti Done Swen Sante

```
Jesyon Done Pasyan:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│        Pasyan                                                │
│           │                                                  │
│           │ Bay/retire aksè                                 │
│           ▼                                                  │
│  ┌─────────────────┐                                        │
│  │  Kontra Entelijan│                                        │
│  │    Konsantman    │                                        │
│  └────────┬────────┘                                        │
│           │                                                  │
│  ┌────────┴────────────────────────────────────────┐       │
│  │                                                  │       │
│  ▼                                                  ▼       │
│ Lopital A                                     Lopital B    │
│ Ka aksede: ✓                                Ka aksede: ✓   │
│                                                              │
│ Asirè                                        Chèchè         │
│ Ka aksede: Limite                          Ka aksede: ✗    │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  DEPO DONE:                                                  │
│  ├── Sou chèn: Pèmisyon aksè, jounal odit                 │
│  └── Deyò chèn: Dosye medikal aktyèl (chifre)             │
│       └── IPFS, depo nuaj, sistèm lopital                 │
│                                                              │
│  Blockchain estoke pwentè ak kontwòl aksè,                  │
│  pa done sante sansib                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Aplikasyon Swen Sante

```
Pwojè Blockchain Swen Sante:

┌────────────────┬────────────────────────────────────────────┐
│ Pwojè          │ Fokis                                      │
├────────────────┼────────────────────────────────────────────┤
│ MediLedger     │ Verifikasyon chenn apwovizyonman famaseutik│
│                │ Gwo konpayi famaseutik patisipe            │
├────────────────┼────────────────────────────────────────────┤
│ Solve.Care     │ Administrasyon swen sante                  │
│                │ Kowòdinasyon swen                          │
├────────────────┼────────────────────────────────────────────┤
│ Patientory     │ Dosye sante pasyan                         │
│                │ Depo konfòm HIPAA                          │
├────────────────┼────────────────────────────────────────────┤
│ BurstIQ        │ Mache done sante                           │
│                │ Blockchain konfòm HIPAA                    │
├────────────────┼────────────────────────────────────────────┤
│ Hashed Health  │ Kalifikasyon swen sante                    │
│                │ Jesyon done fournisè                       │
└────────────────┴────────────────────────────────────────────┘
```

---

## 12.5 Gouvènman ak Idantite

### Ka Itilizasyon Gouvènman

```
┌─────────────────────────────────────────────────────────────┐
│               APLIKASYON BLOCKCHAIN GOUVÈNMAN                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  JESYON IDANTITE                                             │
│  ├── Idantite dijital nasyonal                             │
│  ├── Sètifika nesans/lanmò                                 │
│  ├── Verifikasyon paspò                                    │
│  └── Enskripsyon elektè                                    │
│                                                              │
│  SISTÈM VÒT                                                  │
│  ├── Anrejistreman vòt ki pa ka twonpe                     │
│  ├── Konte transparan                                       │
│  ├── Posibilite vòt a distans                              │
│  └── Defi: Fòse, achte vòt, verifikasyon                   │
│                                                              │
│  REJIS TEREN                                                 │
│  ├── Anrejistreman pwopriyete byen                         │
│  ├── Swivi transfè tit                                     │
│  ├── Redui koripsyon ak diskisyon                          │
│  └── Aplikasyon: Pilòt Jewoji, Syèd                        │
│                                                              │
│  AKIZISYON PIBLIK                                            │
│  ├── Transparans òf                                         │
│  ├── Jesyon kontra                                          │
│  └── Mezi anti-koripsyon                                   │
│                                                              │
│  TAKS AK BENEFIS                                             │
│  ├── Jesyon dosye taks                                     │
│  ├── Distribisyon benefis                                   │
│  └── Prevansyon frod                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Achitekti Idantite Dijital

```
Idantite Oto-Souvren (SSI):

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Idantite Tradisyonèl:                                      │
│                                                              │
│  Gouvènman ──► Bay ID ──► Endividi itilize                 │
│       │                            │                        │
│       │                            │ Prezante a             │
│       │                            ▼                        │
│       └────────────────────► Verifikatè verifye            │
│            (Verifikatè kontakte emetè)                      │
│                                                              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  Idantite Oto-Souvren:                                      │
│                                                              │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐ │
│  │   Emetè     │      │   Kenbe     │      │ Verifikatè  │ │
│  │ (Gouvènman) │      │ (Endividi)  │      │  (Sèvis)    │ │
│  └──────┬──────┘      └──────┬──────┘      └──────┬──────┘ │
│         │                    │                    │         │
│         │ Bay kalifikasyon   │                    │         │
│         │ (reklamasyon siyen)│                    │         │
│         └───────────────────►│                    │         │
│                              │                    │         │
│                              │ Prezante prèv     │         │
│                              │ (divilgasyon      │         │
│                              │  selektif)        │         │
│                              └───────────────────►│         │
│                                                   │         │
│  Wòl Blockchain:                                            │
│  ├── Estoke DID (Idantifyan Desantralize)                 │
│  ├── Estoke chema kalifikasyon                            │
│  ├── Rejis revokasyon                                      │
│  └── PA estoke done pèsonèl                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Aplikasyon Gouvènman

```
Pwojè Blockchain Gouvènman:

┌────────────────┬────────────────────────────────────────────┐
│ Peyi           │ Aplikasyon                                 │
├────────────────┼────────────────────────────────────────────┤
│ Estoni         │ • Idantite dijital e-Rezidans             │
│                │ • Dosye swen sante                         │
│                │ • Sistèm jistis                            │
│                │ • Blockchain gouvènman pi avanse           │
├────────────────┼────────────────────────────────────────────┤
│ Dubai/UAE      │ • Estrateji Blockchain Dubai               │
│                │ • Dokiman gouvènman                        │
│                │ • Objektif: "gouvènman san papye"         │
├────────────────┼────────────────────────────────────────────┤
│ Jewoji         │ • Rejis teren                              │
│                │ • Redui tan enskripsyon                    │
├────────────────┼────────────────────────────────────────────┤
│ Kore di Sid    │ • Lisans kondwi mobil                      │
│                │ • Entegrasyon sèvis piblik                 │
├────────────────┼────────────────────────────────────────────┤
│ Sengapou       │ • Finans komès (TradeTrust)               │
│                │ • Kalifikasyon OpenCerts                   │
├────────────────┼────────────────────────────────────────────┤
│ Swis           │ • Zug: Idantite dijital                    │
│                │ • Inisyativ "Crypto Valley"               │
└────────────────┴────────────────────────────────────────────┘
```

---

## 12.6 Rezime Chapit

### Pwen Kle yo

1. **Blockchain antrepriz diferan siyifikativman** de chèn piblik, priyorize vi prive, pèfòmans, ak gouvènans olye desantralizasyon.

2. **Hyperledger Fabric** se framework blockchain antrepriz ki mennen ak achitekti modilè li ak kanal prive.

3. **Chenn apwovizyonman se yon ajisteman natirèl** pou blockchain, ki pèmèt trasabilite bout-an-bout ak redui frod.

4. **Aplikasyon swen sante** dwe balanse transparans ak egzijans vi prive strik ak konfòmite regilatwa.

5. **Aplikasyon gouvènman** ap avanse, sitou nan jesyon idantite ak rejis teren.

### Tèm Kle

- **Blockchain ak Pèmisyon**: Rezo aksè restrenn
- **Konsòsyòm**: Blockchain milti-òganizasyon
- **Hyperledger**: Pwojè blockchain Fondasyon Linux
- **Chaincode**: Kontra entelijan nan Fabric
- **Kanal**: Sou-rezo prive nan Fabric
- **SSI**: Idantite Oto-Souvren
- **DID**: Idantifyan Desantralize

### Kesyon Revizyon

1. Kilè ou ta dwe chwazi blockchain prive vs piblik?
2. Eksplike fliks tranzaksyon nan Hyperledger Fabric.
3. Ki jan blockchain redui pwodui kontrefè nan chenn apwovizyonman?
4. Ki done ki ale sou chèn vs deyò chèn pou swen sante?
5. Ki sa ki idantite oto-souvren e poukisa li enpòtan?

### Lekti Siplemantè

- Dokimantasyon Hyperledger Fabric
- "Enterprise Blockchain" pa IBM
- Rapò Blockchain Fowòm Ekonomik Mondyal
- Resous Asosyasyon Blockchain Gouvènman

---

*Chapit Anvan: [Chapit 11: NFT ak Aktif Dijital](chapit11-nft.md)*

*Pwochen Pati: [Pati 4: Sijè Avanse & Avni](../pati4-sijè-avanse/chapit13-echèl.md)*
