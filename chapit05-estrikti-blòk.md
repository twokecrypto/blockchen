# Kominote TWOKECRYPTO

# Chapit 5: Estrikti Blòk ak Mekanis Chèn

## Objektif Aprantisaj
Lè ou fini chapit sa a, ou pral kapab:
- Konprann anatomi detaye yon blòk blokchen
- Eksplike kijan tèt blòk ak kò blòk travay ansanm
- Dekri mekanis koneksyon chèn atravè hash
- Konprann pwosesis validasyon blòk
- Eksplike kijan rezolisyon fouchèt kenbe entegrite chèn nan

---

## 5.1 Anatomi yon Blòk

Yon **blòk** se estrikti done fondamantal nan yon blokchen, li genyen yon pakèt tranzaksyon ak metadone ki konekte li ak rès chèn nan.

### Apèsi Konpozan Blòk

```
┌─────────────────────────────────────────────────────────────┐
│                       ESTRIKTI BLÒK                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    TÈT BLÒK                            │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │ Vèsyon           │ Nimewo vèsyon pwotokòl       │  │  │
│  │  │ Hash Anvan       │ Hash blòk anvan an           │  │  │
│  │  │ Rasin Merkle     │ Rasin pyebwa tranzaksyon     │  │  │
│  │  │ Mak Tan        │ Lè kreyasyon blòk            │  │  │
│  │  │ Difikilte/Bits   │ Sib difikilte minen         │  │  │
│  │  │ Nonce            │ Kontè pou minen PoW         │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    KÒ BLÒK                             │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │ Kantite Tranzaksyon │ Nonm tranzaksyon         │  │  │
│  │  │ Lis Tranzaksyon     │ Tout tranzaksyon nan blòk │  │  │
│  │  │   ├── Tranzaksyon 1 (Coinbase)                  │  │  │
│  │  │   ├── Tranzaksyon 2                             │  │  │
│  │  │   ├── Tranzaksyon 3                             │  │  │
│  │  │   └── ... Tranzaksyon N                         │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Egzanp Blòk Bitkwen

```
Blòk #800,000 (Vre Blòk Bitkwen)
┌─────────────────────────────────────────────────────────────┐
│ Tèt Blòk (80 bayt)                                         │
├─────────────────────────────────────────────────────────────┤
│ Vèsyon:         0x20000000 (536870912)                      │
│ Hash Anvan:     00000000000000000002a7c...                  │
│ Rasin Merkle:   b205c64a93b5a574c7d...                      │
│ Mak Tan:      2023-07-24 09:34:21 UTC                     │
│ Bits:           0x17053894 (Kodaj difikilte)                │
│ Nonce:          2,083,236,893                               │
├─────────────────────────────────────────────────────────────┤
│ Kò Blòk                                                     │
├─────────────────────────────────────────────────────────────┤
│ Kantite Tranzaksyon: 3,721                                  │
│ Gwosè Blòk: 1,563,848 bayt                                 │
│ Pwa Blòk: 3,993,153 WU                                      │
│ Total BTC Transfere: 5,432.18 BTC                           │
└─────────────────────────────────────────────────────────────┘
```

### Estrikti Blòk Eteryòm

Blòk Eteryòm gen plis konpleksite:

```
┌─────────────────────────────────────────────────────────────┐
│              TÈT BLÒK ETHEREUM                               │
├─────────────────────────────────────────────────────────────┤
│ parentHash       │ Hash blòk paran                          │
│ ommersHash       │ Hash lis blòk ommer (tonton)             │
│ beneficiary      │ Adrès pou resevwa frè                    │
│ etaRoot        │ Rasin eta apre egzekisyon                │
│ tranzaksyonsRoot │ Rasin trie tranzaksyon                   │
│ receiptsRoot     │ Rasin trie resi                          │
│ logsBloom        │ Filtè Bloom pou log                      │
│ difikilte       │ Difikilte blòk (abandone apre fusion)    │
│ number           │ Wotè blòk                                │
│ gasLimit         │ Maksimòm gaz pèmèt                       │
│ gasUsed          │ Gaz konsome pa tranzaksyon               │
│ mak tan        │ Mak Tan Unix                           │
│ extraData        │ Done abitrè (≤32 bayt)                  │
│ mixHash          │ Hash pou PoW (abandone)                  │
│ nonce            │ Nonce PoW (abandone)                     │
│ baseFeePerGas    │ Frè baz (EIP-1559)                       │
│ withdrawalsRoot  │ Retrè validatè (apre fusion)             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5.2 Tèt Blòk ak Kò Blòk

### Analiz Pwofon Tèt Blòk

**Tèt blòk** la se yon rezime konpak blòk la, esansyèl pou kliyan lejè ak verifikasyon chèn.

#### Eksplikasyon Chan Tèt

```
┌─────────────────────────────────────────────────────────────┐
│                    DETAY CHAN TÈT                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  VÈSYON (4 bayt)                                           │
│  ├── Endike règ pwotokòl pou blòk sa a                      │
│  ├── Pèmèt soft fouk atravè siyalizasyon vèsyon             │
│  └── Bitkwen: BIP9 itilize bit vèsyon pou amelyorasyon      │
│                                                              │
│  HASH BLÒK ANVAN (32 bayt)                                 │
│  ├── Hash SHA-256 tèt blòk anvan an                         │
│  ├── Kreye "chèn" nan blokchen                            │
│  └── Chanje nenpòt zansèt envalide tout desandan            │
│                                                              │
│  RASIN MERKLE (32 bayt)                                    │
│  ├── Hash rasin tout tranzaksyon nan blòk                   │
│  ├── Pwouve inklizyon tranzaksyon efikasman                 │
│  └── Nenpòt chanjman tranzaksyon = rasin diferan            │
│                                                              │
│  TIMESTAMP (4 bayt)                                        │
│  ├── Mak Tan Unix (segonn depi 1970-01-01)                │
│  ├── Dwe pi gran pase medyàn 11 dènye blòk yo               │
│  └── Pa dwe plis pase 2 èdtan nan lavni                     │
│                                                              │
│  SIB DIFIKILTE (4 bayt)                                    │
│  ├── Reprezantasyon konpak sib hash                         │
│  ├── Hash blòk dwe mwens pase sib sa a                      │
│  └── Ajiste chak 2016 blòk nan Bitkwen                      │
│                                                              │
│  NONCE (4 bayt)                                            │
│  ├── Kontè modifye pandan minen                            │
│  ├── Konbine ak extra nonce lè li fini                      │
│  └── Fè hash blòk rive nan sib difikilte                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Kontni Kò Blòk

**Kò blòk** la genyen done tranzaksyon aktyèl yo.

```
Estrikti Kò Blòk:

┌─────────────────────────────────────────────────────────────┐
│  Lis Tranzaksyon                                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TX 0: TRANZAKSYON COINBASE (Rekonpans Blòk)                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Antre: Pa genyen (pyès monnen jenere)               │   │
│  │ Sòti: Adrès minè resevwa rekonpans + frè            │   │
│  │ Ekstra: Ka genyen done abitrè (jiska 100 bayt)     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  TX 1-N: TRANZAKSYON REGILYE                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ TX 1: Alice → Bob (0.5 BTC)                          │   │
│  │ TX 2: Carol → Dave (1.2 BTC)                         │   │
│  │ TX 3: Eve → Frank (0.1 BTC)                          │   │
│  │ ...                                                  │   │
│  │ TX N: Dènye tranzaksyon                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konsiderasyon Gwosè Blòk

```
Ekonomi Gwosè Blòk:

┌────────────────────────────────────────────────────────────┐
│              Konpwomi Gwosè Blòk                            │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  BLÒK PI GWO                      BLÒK PI PITI              │
│  ├── Plis tranzaksyon/blòk        ├── Pwopagasyon pi vit    │
│  ├── Pi gwo debi                  ├── Mwens bezwen materyèl │
│  ├── Frè pi ba (plis espas)       ├── Plis desantralize     │
│  ├── Pwopagasyon pi lan           ├── Frè pi wo             │
│  └── Presyon santralizasyon       └── Debi pi ba            │
│                                                             │
│  Bitkwen: 1 MB (4 MB ak pwa SegWit)                        │
│  Bitkwen Cash: 32 MB                                        │
│  Eteryòm: Varyab (limit gaz ~30M)                          │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

---

## 5.3 Mekanis Koneksyon Chèn

"Chèn" nan blokchen soti nan chak blòk ki genyen hash blòk anvan li.

### Koneksyon Hash

```
Fòmasyon Chèn Atravè Hash:

Blòk 100                    Blòk 101                    Blòk 102
┌────────────────────┐      ┌────────────────────┐      ┌────────────────────┐
│ Tèt                │      │ Tèt                │      │ Tèt                │
│ ┌────────────────┐ │      │ ┌────────────────┐ │      │ ┌────────────────┐ │
│ │Anvan: 0x7a3b...│ │      │ │Anvan: 0x9c2d...─┼─┼──────┼─│Anvan: 0x4e8f...─│─┼─────►
│ │Merkle: 0x4f2...│ │      │ │Merkle: 0x8b1...│ │      │ │Merkle: 0x2c7...│ │
│ │Lè: 1690000...  │ │      │ │Lè: 1690001...  │ │      │ │Lè: 1690002...  │ │
│ │Nonce: 12345678 │ │      │ │Nonce: 87654321 │ │      │ │Nonce: 11223344 │ │
│ └────────────────┘ │      │ └────────────────┘ │      │ └────────────────┘ │
│                    │      │                    │      │                    │
│ Hash: 0x9c2d...  ──┼──────┼─►                  │      │                    │
│                    │      │ Hash: 0x4e8f... ───┼──────┼─►                  │
└────────────────────┘      └────────────────────┘      └────────────────────┘
```

### Imutabilite Atravè Hachaj

Chanje nenpòt done nan yon blòk chanje hash li, ki kase chèn nan:

```
Tantativ Manipilasyon:

ANVAN (Chèn Valid):
Blòk 100 ────► Blòk 101 ────► Blòk 102 ────► Blòk 103
Hash: 0x9c2d   Hash: 0x4e8f    Hash: 0x7b3a    Hash: 0x1f9e
               Anvan: 0x9c2d   Anvan: 0x4e8f   Anvan: 0x7b3a
                    ✓               ✓               ✓

APRE (Manipile Blòk 101):
Blòk 100 ────► Blòk 101* ──X── Blòk 102 ────► Blòk 103
Hash: 0x9c2d   Hash: 0x8888     Hash: 0x7b3a    Hash: 0x1f9e
               Anvan: 0x9c2d    Anvan: 0x4e8f   Anvan: 0x7b3a
                    ✓          Diferan!✗             ✓
                               Chèn kase!
```

### Blòk Jenèz

**Blòk jenèz** (Blòk 0) se premye blòk la, kode di nan lojisyèl la.

```
Blòk Jenèz Bitkwen (Blòk 0):

┌─────────────────────────────────────────────────────────────┐
│ Hash: 000000000019d6689c085ae165831e934ff763ae46a2a6c172b3 │
│                                                              │
│ Hash Anvan: 0x0000...0000 (tout zewo - pa gen predesesè)    │
│ Mak Tan: 2009-01-03 18:15:05 UTC                          │
│ Nonce: 2,083,236,893                                        │
│                                                              │
│ Mesaj Coinbase:                                              │
│ "The Times 03/Jan/2009 Chancellor sou brink de second        │
│  bailout pou banks"                                          │
│                                                              │
│ Rekonpans: 50 BTC (pa ka depanse akoz yon bòg nan kòd la)   │
└─────────────────────────────────────────────────────────────┘
```

---

## 5.4 Validasyon Blòk

Lè yon noud resevwa yon nouvo blòk, li dwe valide li anvan aksepte li.

### Etap Validasyon

```
┌─────────────────────────────────────────────────────────────┐
│                  PWOSESIS VALIDASYON BLÒK                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. VERIFIKASYON ESTRIKTI                                   │
│     ├── Gwosè blòk nan limit                                │
│     ├── Fòma tèt kòrèk                                      │
│     ├── Premye tranzaksyon se coinbase                      │
│     └── Mak Tan rezonab                                   │
│                                                              │
│  2. VALIDASYON TÈT                                          │
│     ├── Hash anvan matche ak blòk konnen                    │
│     ├── Prèv Travay valid (hash < sib)                    │
│     ├── Difikilte kòrèk pou wotè                            │
│     └── Mak Tan nan ran akseptab                          │
│                                                              │
│  3. VALIDASYON TRANZAKSYON                                  │
│     ├── Tout tranzaksyon sentaktikman valid                 │
│     ├── Pa gen double-depans nan blòk                       │
│     ├── Tout antre refere UTXO valid                        │
│     ├── Tout siyati valid                                   │
│     ├── Valè antre ≥ valè sòti                              │
│     └── Rekonpans coinbase kòrèk                            │
│                                                              │
│  4. VERIFIKASYON RASIN MERKLE                               │
│     └── Rasin Merkle kalkile matche ak tèt                  │
│                                                              │
│  5. VERIFIKASYON KONTÈKS                                    │
│     ├── Wotè blòk kòrèk                                     │
│     ├── Pa gen konfli ak chèn egzistan                      │
│     └── Aktivasyon BIP respekte                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Rezilta Validasyon

```
Blòk Resevwa → Validasyon

         │
         ▼
┌─────────────────┐
│   Blòk Valid    │──────► Ajoute nan blokchen
└─────────────────┘        Pwopaje bay zanmi
         │
         │ Envalid
         ▼
┌─────────────────────────────────────────────┐
│              REZON REJÈ                      │
├─────────────────────────────────────────────┤
│ • PoW envalid (hash > sib)                  │
│ • Movè hash blòk anvan                       │
│ • Siyati tranzaksyon envalid                 │
│ • Tantativ double-depans                     │
│ • Rekonpans blòk enkòrèk                     │
│ • Mak Tan twò lwen nan lavni               │
│ • Gwosè blòk depase limit                    │
│ • Rasin Merkle envalid                       │
└─────────────────────────────────────────────┘
         │
         ▼
    Rejte blòk
    (Ka bani zanmi ki voye blòk envalid)
```

---

## 5.5 Rezolisyon Fouchèt

Yon **fouchèt** rive lè de blòk valid kreye an menm tan, sa kreye pwent chèn ki nan konpetisyon.

### Tip Fouchèt

```
┌─────────────────────────────────────────────────────────────┐
│                      TIP FOUCHÈT                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. FOUCHÈT NATIRÈL/TANPORÈ (Blòk rans)                     │
│                                                              │
│     ──●──●──●──●──●──┬──●                                   │
│                      │                                       │
│                      └──● (òfelen)                          │
│                                                              │
│     Koz: De minè jwenn blòk an menm tan                     │
│     Rezolisyon: Chèn pi long genyen                         │
│                                                              │
│  ────────────────────────────────────────────────────────   │
│                                                              │
│  2. SOFT FORK (Amelyorasyon konpatib an aryè)               │
│                                                              │
│     Ansyen règ: ──●──●──●──●──●──●──●                       │
│                          │                                   │
│     Nouvo règ:           ●──●──●──● (sou-ansanm ansyen)     │
│                                                              │
│     Ansyen noud aksepte nouvo blòk                          │
│     Egzanp: SegWit                                           │
│                                                              │
│  ────────────────────────────────────────────────────────   │
│                                                              │
│  3. HARD FORK (Pa konpatib an aryè)                         │
│                                                              │
│     Orijinal: ──●──●──●──●──●──●──●                         │
│                          │                                   │
│     Fouke:               ●──●──●──● (nouvo règ)             │
│                                                              │
│     Kreye de chèn separe                                     │
│     Egzanp: Bitkwen Cash, Eteryòm Classic                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Règ Chèn Pi Long (Konsansis Nakamoto)

```
Egzanp Rezolisyon Fouchèt:

Lè T0: Pwent chèn nan blòk 100
         ──●──●──●──●
                   100

Lè T1: De minè jwenn blòk 101 an menm tan

         ──●──●──●──●──●  Blòk 101A (Minè A)
                   100 └──●  Blòk 101B (Minè B)

Rezo divize:
├── Kèk noud wè 101A premye → etann chèn sa a
└── Kèk noud wè 101B premye → etann chèn sa a

Lè T2: Minè jwenn blòk 102 sou tèt 101A

         ──●──●──●──●──●──●  Blòk 102 (etann 101A)
                   100 └──●  Blòk 101B (kounye a òfelen)

Rezolisyon:
├── Chèn ak 101A + 102 pi long (plis travay)
├── Tout noud chanje pou chèn pi long
└── Blòk 101B vin "òfelen" oswa "rans"
└── Tranzaksyon nan 101B retounen nan mempool
```

### Reyòganizasyon (Reorg)

Yon **reyòganizasyon chèn** rive lè yon noud chanje pou yon chèn pi long.

```
Pwosesis Reyòganizasyon:

ANVAN (Vi noud la):
──●──●──●──●──●──●
        A   B   C  (Blòk noud la genyen)

APRE (Chèn pi long dekouvri):
──●──●──●──●──●──●──●
        A'  B'  C'  D' (Chèn konpetitif pi long)

Etap Reorg:
1. Dekonekte blòk C, B, A (lòd envès)
2. Retounen tranzaksyon yo nan mempool
3. Konekte blòk A', B', C', D'
4. Retire tranzaksyon konfime nan mempool
5. Alèt pou nenpòt double-depans
```

### Pwofondè Konfimasyon

Plis konfimasyon = plis sekirite:

```
Sekirite Konfimasyon:

Blòk 100 ← Tranzaksyon enkli isit
  ↓
Blòk 101 ← 1 konfimasyon
  ↓
Blòk 102 ← 2 konfimasyon
  ↓
Blòk 103 ← 3 konfimasyon
  ↓
Blòk 104 ← 4 konfimasyon
  ↓
Blòk 105 ← 5 konfimasyon
  ↓
Blòk 106 ← 6 konfimasyon (estanda Bitkwen)

Pwobabilite anile diminye eksponansyèlman:
┌──────────────────┬────────────────────────────┐
│ Konfimasyon      │ Pwobabilite Anilasyon      │
├──────────────────┼────────────────────────────┤
│ 1                │ ~25% (si atakan gen 30%)   │
│ 2                │ ~12%                       │
│ 3                │ ~5%                        │
│ 6                │ <0.1%                      │
│ 12               │ Pratikman enposib          │
└──────────────────┴────────────────────────────┘
```

---

## 5.6 Rezime Chapit

### Pwen Kle

1. **Blòk genyen tèt ak kò**—tèt bay rezime konpak pandan kò genyen done tranzaksyon.

2. **Mekanis koneksyon chèn** atravè hash kriptografik kreye imutabilite—chanje nenpòt blòk envalide tout blòk ki vini apre.

3. **Validasyon blòk** enplike plizyè verifikasyon enkli estrikti, tèt, tranzaksyon, ak validasyon kontèks.

4. **Fouchèt rezoud** lè itilize règ chèn pi long (plis travay akimile), ak konfimasyon pi pwofon bay plis sekirite.

5. **Konprann estrikti blòk** esansyèl pou enplemante noud, bous, ak aplikasyon blokchen.

### Tèm Kle

- **Tèt Blòk**: Metadone ki rezime kontni blòk
- **Kò Blòk**: Resipyan done tranzaksyon
- **Rasin Merkle**: Hash ki reprezante tout tranzaksyon
- **Blòk Jenèz**: Premye blòk nan chèn nan
- **Fouchèt**: Divizyon nan blokchen
- **Blòk Òfelen**: Blòk valid ki pa nan chèn prensipal la
- **Reorg**: Reyòganizasyon chèn pou yon chèn pi long
- **Konfimasyon**: Blòk ki bati sou tèt blòk yon tranzaksyon

### Kesyon Revizyon

1. Ki sis chan prensipal nan yon tèt blòk Bitkwen?
2. Poukisa chanje yon tranzaksyon nan blòk 100 afekte blòk 200?
3. Ki verifikasyon validasyon yon blòk dwe pase anvan akseptasyon?
4. Kijan règ chèn pi long rezoud fouchèt tanporè?
5. Poukisa echanj mande plizyè konfimasyon anvan kredite depo?

### Lekti Adisyonèl

- Referans Devlopè Bitkwen: Estrikti Blòk
- Papye Jòn Eteryòm: Fòma Blòk ak Tranzaksyon
- Antonopoulos, A. "Mastering Bitkwen" Chapit 9: blokchen la

---

*Chapit Anvan: [Chapit 4: Mekanis Konsansis](../pati1-fondasyon/chapit04-konsansis.md)*

*Pwochen Chapit: [Chapit 6: Tranzaksyon ak Skrip](chapit06-tranzaksyon.md)*
