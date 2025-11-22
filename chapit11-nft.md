# Kominote TWOKECRYPTO

# Chapit 11: NFT ak Aktif Dijital

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Konprann ki sa ki fè NFT inik e ki jan yo fonksyone
- Eksplike estanda token NFT prensipal yo
- Navige mache NFT ak mekanis yo
- Idantifye ka itilizasyon pi lwen pase atizay dijital
- Konprann konsiderasyon legal ak etik

---

## 11.1 Konprann Token Non-Fongib

Yon **Token Non-Fongib (NFT)** se yon aktif dijital inik ki estoke sou yon blockchain ki reprezante pwopriyete yon atik espesifik—dijital oswa fizik.

### Fongib vs Non-Fongib

```
┌─────────────────────────────────────────────────────────────┐
│              FONGIB vs NON-FONGIB                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  FONGIB (Entèchanjab)                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Chak inite idantik ak yon lòt                     │   │
│  │ • Ka divize an pi piti inite                        │   │
│  │ • Valè baze sou kantite                             │   │
│  │                                                      │   │
│  │ Egzanp:                                             │   │
│  │ ├── Lajan ($1 = $1)                                │   │
│  │ ├── Bitcoin (1 BTC = 1 BTC)                        │   │
│  │ ├── Token ERC-20                                   │   │
│  │ └── Makandiz (1 ons lò = 1 ons lò)                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  NON-FONGIB (Inik)                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ • Chak inite inik e distenge                        │   │
│  │ • Pa kapab divize                                   │   │
│  │ • Valè baze sou pwopriyete inik                     │   │
│  │                                                      │   │
│  │ Egzanp:                                             │   │
│  │ ├── Atizay (Mona Lisa ≠ nenpòt lòt penti)          │   │
│  │ ├── Byen imobilye (chak pwopriyete inik)           │   │
│  │ ├── Koleksyon (kat bezbòl espesifik)               │   │
│  │ └── Dokiman idantite                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Ki Jan NFT Fonksyone

```
Estrikti NFT:

┌─────────────────────────────────────────────────────────────┐
│                      ANATOMI NFT                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SOU CHÈN (Estoke sou blockchain)                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Token ID: 12345                                      │   │
│  │ Adrès Kontra: 0x1234...5678                          │   │
│  │ Pwopriyetè: 0xabcd...efgh                            │   │
│  │ Metadata URI: ipfs://Qm.../metadata.json            │   │
│  │ Kreyatè: 0x9876...5432                               │   │
│  │ Redevans: 5%                                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  DEYÒ CHÈN (Jeneralman IPFS oswa sèvè santralize)          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ metadata.json:                                       │   │
│  │ {                                                    │   │
│  │   "name": "Cool Art #12345",                        │   │
│  │   "description": "Yon zèv atizay dijital inik",    │   │
│  │   "image": "ipfs://Qm.../image.png",               │   │
│  │   "attributes": [                                   │   │
│  │     {"trait_type": "Background", "value": "Blue"}, │   │
│  │     {"trait_type": "Rarity", "value": "Legendary"} │   │
│  │   ]                                                 │   │
│  │ }                                                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Klarifikasyon Pwopriyete NFT

```
Ki Sa Ou Posede ak yon NFT:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  OU POSEDE:                                                  │
│  ├── Token la (anrejistreman blockchain pwopriyete)        │
│  ├── Dwa espesifye nan tèm NFT a                           │
│  ├── Kapasite pou transfere/vann token la                  │
│  └── Dwa lafyète / estati sosyal                           │
│                                                              │
│  OU JENERALMAN PA POSEDE:                                   │
│  ├── Dwa otè sou zèv anba a                                │
│  ├── Dwa pou kreye derive                                  │
│  ├── Dwa itilizasyon komèsyal (sof si espesifye)          │
│  └── Fichye imaj aktyèl la (jis yon lyen pou li)          │
│                                                              │
│  VARYE PA PWOJÈ:                                            │
│  ├── Gen kèk ki bay dwa komèsyal konplè (CC0, Bored Apes) │
│  ├── Gen kèk ki bay dwa afichaj limite sèlman             │
│  └── Gen kèk ki bay dwa IP lye ak pwopriyete token        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 11.2 Estanda NFT (ERC-721, ERC-1155)

### ERC-721: Estanda NFT Orijinal la

```solidity
// Entèfas Nwayo ERC-721
interface IERC721 {
    // Evènman transfere
    event Transfer(address indexed from, address indexed to, uint256 indexed tokenId);
    event Approval(address indexed owner, address indexed approved, uint256 indexed tokenId);
    event ApprovalForAll(address indexed owner, address indexed operator, bool approved);

    // Balans ak pwopriyete
    function balanceOf(address owner) external view returns (uint256 balance);
    function ownerOf(uint256 tokenId) external view returns (address owner);

    // Transfè
    function safeTransferFrom(address from, address to, uint256 tokenId) external;
    function transferFrom(address from, address to, uint256 tokenId) external;

    // Apwobasyon
    function approve(address to, uint256 tokenId) external;
    function getApproved(uint256 tokenId) external view returns (address operator);
    function setApprovalForAll(address operator, bool _approved) external;
    function isApprovedForAll(address owner, address operator) external view returns (bool);
}
```

### ERC-1155: Estanda Milti-Token

```
ERC-721 vs ERC-1155:

┌────────────────────┬─────────────────────┬─────────────────────┐
│ Karakteristik      │ ERC-721             │ ERC-1155            │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Tip token          │ NFT sèlman          │ NFT + Fongib        │
│ Transfè an gwoup   │ Non (youn pa youn)  │ Wi (plizyè)         │
│ Kontra pa tip      │ Yon kontra = yon    │ Yon kontra = anpil  │
│                    │ koleksyon NFT       │ tip token           │
│ Efikasite gaz      │ Pi wo pa transfè    │ Pi ba (an gwoup)    │
│ Ka itilizasyon     │ Atik inik           │ Atik jwèt           │
│                    │                     │ (nepe = fongib,     │
│                    │                     │ lejandè = NFT)      │
└────────────────────┴─────────────────────┴─────────────────────┘

Egzanp ERC-1155:
┌─────────────────────────────────────────────────────────────┐
│ Yon Sèl Kontra                                               │
├─────────────────────────────────────────────────────────────┤
│ Token ID 1: Pyès Lò (Fongib) - 1,000,000 pwovizyon         │
│ Token ID 2: Pyès Ajan (Fongib) - 5,000,000 pwovizyon       │
│ Token ID 3: Nepe Lejandè #1 (NFT) - 1 pwovizyon            │
│ Token ID 4: Nepe Lejandè #2 (NFT) - 1 pwovizyon            │
│ Token ID 5: Amoni Komen (Semi-fongib) - 100 pwovizyon      │
└─────────────────────────────────────────────────────────────┘
```

### Lòt Estanda NFT

```
Estanda NFT pa Chèn:

┌───────────────┬────────────────────────────────────────────┐
│ Blockchain    │ Estanda                                    │
├───────────────┼────────────────────────────────────────────┤
│ Ethereum      │ ERC-721, ERC-1155, ERC-6551 (Token Bound) │
│ Solana        │ Estanda Token Metaplex                    │
│ Flow          │ Estanda NFT Cadence                        │
│ Tezos         │ FA2 (Milti-Aktif)                         │
│ Bitcoin       │ Ordinals (Enskripsyon)                     │
│ Polygon       │ ERC-721/1155 (konpatib EVM)               │
└───────────────┴────────────────────────────────────────────┘

ERC-6551: Kont Token Bound (TBA)
├── NFT ka posede lòt aktif
├── Chak NFT gen pwòp adrès pòtfèy li
└── Pèmèt NFT ak envantè, idantite sou chèn
```

---

## 11.3 Mache NFT

### Mache Prensipal yo

```
┌─────────────────────────────────────────────────────────────┐
│                   MACHE NFT                                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  OBJEKTIF JENERAL                                            │
│  ├── OpenSea - Pi gwo, milti-chèn                          │
│  ├── Blur - Komèsan pwofesyonèl, zero frè                  │
│  ├── Rarible - Pwopriyete kominote                         │
│  └── LooksRare - Ankourajman token                         │
│                                                              │
│  KONSANTRE SOU ATIZAY / KIRÈTE                              │
│  ├── Foundation - Kreyatè sou envitasyon sèlman            │
│  ├── SuperRare - Atizay dijital wo valè                    │
│  └── Nifty Gateway - Lanse selebrite                       │
│                                                              │
│  ESPESIFIK CHÈN                                              │
│  ├── Magic Eden - Solana, Bitcoin Ordinals                 │
│  ├── Objkt - Tezos                                         │
│  └── Immutable X - NFT jwèt (L2)                           │
│                                                              │
│  AGREGATÈ                                                    │
│  ├── Gem (kounye a pati de OpenSea)                        │
│  ├── Blur                                                   │
│  └── Reservoir                                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mekanik Mache

```
Tip Vant NFT:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  LIS PRI FIKS                                                │
│  ├── Vandè fikse pri                                        │
│  ├── Premye achtè nan pri a genyen                         │
│  └── Ka anile/mete ajou                                    │
│                                                              │
│  ANKAN                                                       │
│  ├── Ankan Anglè: Pri monte                                │
│  │   └── Pi gwo òf nan fen an genyen                       │
│  ├── Ankan Olandè: Pri desann                              │
│  │   └── Premye pri aksepte genyen                         │
│  └── Ankan Rezèv: Pri minimòm obligatwa                    │
│                                                              │
│  SISTÈM ÒF                                                   │
│  ├── Achtè fè òf sou atik liste/pa liste                   │
│  ├── Vandè ka aksepte nenpòt òf                            │
│  └── Òf koleksyon (nenpòt atik nan koleksyon)              │
│                                                              │
│  FRÈ:                                                        │
│  ├── Frè platfòm: 0-2.5%                                   │
│  ├── Redevans kreyatè: 0-10% (de pli zan pli opsyonèl)    │
│  └── Frè gaz: Varyab                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Deba Redevans

```
Redevans Kreyatè:

MODÈL TRADISYONÈL:
Kreyatè kreye NFT → Vann pou 1 ETH
├── NFT revann pou 10 ETH
├── Kreyatè resevwa 10% redevans (1 ETH)
└── Revni kontinye pou kreyatè

REYALITE AKTYÈL:
├── Redevans PA obligatwa sou chèn
├── Mache ka chwazi respekte oswa pa respekte
├── Blur/lòt fè redevans opsyonèl → presyon sou tout
└── Anpil koleksyon kounye a 0% redevans

SOLISYON ESEYE:
├── ERC-2981 (Estanda redevans) - Konsèy sèlman
├── Filt operatè (bloke mache san redevans)
├── Token soulbound (pa transferab)
└── Kontra aplikasyon redevans (siksè limite)
```

---

## 11.4 Ka Itilizasyon Pi Lwen Pase Atizay

### Jwèt ak Metavès

```
┌─────────────────────────────────────────────────────────────┐
│                  KA ITILIZASYON NFT JWÈT                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ATIK NAN JWÈ                                                │
│  ├── Zam, amoni, po                                         │
│  ├── Vrè pwopriyete (pa bloke nan jwèt)                    │
│  ├── Entèoperabilite ant jwèt (limite)                     │
│  └── Echanj jwè-a-jwè                                       │
│                                                              │
│  TEREN VITYÈL                                                │
│  ├── Decentraland, The Sandbox                              │
│  ├── Bati eksperyans sou teren ou posede                   │
│  └── Monetize atravè piblisite/evènman                     │
│                                                              │
│  KARAKTÈ / AVATA                                             │
│  ├── Karaktè jwab inik                                      │
│  ├── Pwogresyon lye ak NFT                                 │
│  └── Mekanik lwaye/prete                                    │
│                                                              │
│  JWE-POU-TOUCHE                                              │
│  ├── Touche token/NFT atravè gameplay                      │
│  ├── Axie Infinity te pyonye modèl la                      │
│  └── Defi dirabilite                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Idantite ak Kalifikasyon

```
Aplikasyon NFT Idantite:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  IDANTITE DIJITAL                                            │
│  ├── Domèn ENS (non-ou.eth)                                │
│  ├── Idantifyan desantralize (DIDs)                        │
│  └── Token soulbound (kalifikasyon pa transferab)          │
│                                                              │
│  KALIFIKASYON & SÈTIFIKASYON                                │
│  ├── Sètifika edikasyon                                    │
│  ├── Kalifikasyon pwofesyonèl                              │
│  ├── Badj fini kou                                          │
│  └── Verifyab sou chèn                                     │
│                                                              │
│  MANM & AKSÈ                                                 │
│  ├── Manm klib/kominote                                    │
│  ├── Tikè evènman                                          │
│  ├── Lisans lojisyèl                                       │
│  └── Aksè kontni bloke                                     │
│                                                              │
│  REPUTASYON                                                  │
│  ├── Istwa aktivite sou chèn                               │
│  ├── Badj kontribisyon                                     │
│  └── Nòt kredi (eksperimantal)                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Aktif Reyèl (RWAs)

```
Tokenizasyon Aktif Fizik:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  BYEN IMOBILYE                                               │
│  ├── Tit pwopriyete kòm NFT                                │
│  ├── Pwopriyete fraksyone                                   │
│  ├── Distribisyon lwaye otomatik                           │
│  └── Defi: Rekonesans legal                                │
│                                                              │
│  BYEN LIKS                                                   │
│  ├── Otantifikasyon mont/sak                               │
│  ├── Swivi pwovenans                                       │
│  ├── Fasilite mache segondè                                │
│  └── Egzanp: Breitling, LVMH                               │
│                                                              │
│  KOLEKSYON                                                   │
│  ├── Kat espò (NBA Top Shot)                               │
│  ├── Kat echanj                                             │
│  └── Fizik + dijital ("phygital")                          │
│                                                              │
│  CHENN APWOVIZYONMAN                                         │
│  ├── Verifikasyon otantisite pwodui                        │
│  ├── Swivi orijin                                           │
│  └── Swivi famaseutik                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 11.5 Konsiderasyon Legal ak Etik

### Kesyon Legal

```
┌─────────────────────────────────────────────────────────────┐
│                    KONSIDERASYON LEGAL                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  DWA OTÈ & PI                                                │
│  ├── Ki moun ki posede zèv anba a?                         │
│  ├── Èske ou ka kreye NFT pou atizay ou pa posede? (Non)   │
│  ├── Ki dwa ki transfere ak NFT? (Varye)                   │
│  └── Pèmisyon zèv derive                                   │
│                                                              │
│  LWA SEKIRITE                                                │
│  ├── Èske NFT yo se sekirite? (Jeneralman non, men depann) │
│  ├── NFT fraksyone plis chans pou yo sekirite             │
│  └── Pwomès pwofi nan efò lòt moun = sekirite             │
│                                                              │
│  ENPLIKASYON TAKS                                            │
│  ├── Vant NFT: Taks plis-vali                              │
│  ├── Redevans kreyatè: Taks revni                          │
│  ├── Kategori "Koleksyon" (to pi wo nan US)               │
│  └── Konpleksite transfwontalye                            │
│                                                              │
│  PWOTEKSYON KONSOMATÈ                                        │
│  ├── Rug pulls ak frod                                     │
│  ├── Maketing twonpe                                       │
│  └── Aplikasyon tèm sèvis                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Enkyetid Etik

```
Kesyon Etik NFT:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  ENPAK ANVIWÒNMAN                                            │
│  ├── Kreyasyon PoW (anvan Merge Ethereum)                  │
│  ├── Siyifikativman redui aprè merge (~99.9%)              │
│  └── Toujou gen deba sou nenpòt itilizasyon blockchain     │
│                                                              │
│  VÒL ATIZAY                                                  │
│  ├── Zèv atis kreye kòm NFT san pèmisyon                   │
│  ├── Difisil pou anpeche a echèl                           │
│  └── Platfòm gen difikilte pou modere                      │
│                                                              │
│  ECHANJ LAVE                                                 │
│  ├── Vann ba tèt ou pou gonfle "valè"                     │
│  ├── Komen pou rekòlte rekonpans mache                     │
│  └── Twonpe achtè sou vrè mache a                          │
│                                                              │
│  SPEKILASYON & EKZAJERASYON                                  │
│  ├── Maketing kondui pa FOMO                               │
│  ├── Andòsman selebrite san divilgasyon                    │
│  └── Eskèm pump ak dump                                    │
│                                                              │
│  AKSESIBILITE                                                │
│  ├── Frè gaz eskli anpil patisipan                         │
│  ├── Baryè teknik pou antre                                │
│  └── Avantaj adoptè bonè                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 11.6 Rezime Chapit

### Pwen Kle yo

1. **NFT reprezante pwopriyete dijital inik** sou blockchain, diferan de token fongib tankou kriptomonè.

2. **ERC-721 ak ERC-1155** se estanda prensipal yo, ak 1155 ki ofri efikasite pou jwèt ak koleksyon mikse.

3. **Mache yo evolye rapidman**, ak aplikasyon redevans ki tounen yon gwo deba nan endistri a.

4. **Ka itilizasyon depase atizay** pou rive nan jwèt, idantite, kalifikasyon, ak tokenizasyon aktif reyèl.

5. **Konsiderasyon legal ak etik** mande atansyon swa, espesyalman konsènan dwa PI, lwa sekirite, ak enpak anviwònman.

### Tèm Kle

- **NFT**: Token Non-Fongib
- **ERC-721**: Estanda NFT Ethereum
- **ERC-1155**: Estanda milti-token
- **Metadata**: Done deyò chèn ki dekri NFT a
- **Redevans**: Frè kreyatè sou vant segondè
- **Soulbound**: Token ki pa transferab
- **RWA**: Aktif Reyèl
- **Echanj Lave**: Oto-echanj pou gonfle metrik

### Kesyon Revizyon

1. Ki sa ki fè yon NFT "non-fongib"?
2. Konpare estanda ERC-721 ak ERC-1155.
3. Poukisa redevans difisil pou aplike sou chèn?
4. Ki twa ka itilizasyon pou NFT pi lwen pase atizay dijital?
5. Ki konsiderasyon legal ki aplike pou kreyatè NFT?

### Lekti Siplemantè

- Espesifikasyon EIP-721 ak EIP-1155
- Dokimantasyon OpenSea
- "NFT ak Lalwa" (Divès analiz legal)
- Dokimantasyon NFT Ethereum.org

---

*Chapit Anvan: [Chapit 10: Finans Desantralize (DeFi)](chapit10-defi.md)*

*Pwochen Chapit: [Chapit 12: Blockchain Antrepriz](chapit12-antrepriz.md)*
