# Kominote TWOKECRYPTO

# Chapit 6: Tranzaksyon ak Skrip

## Objektif Aprantisaj
Lè ou fini chapit sa a, ou pral kapab:
- Konprann estrikti detaye tranzaksyon blokchen
- Konpare modèl UTXO ak modèl kont
- Eksplike pwosesis validasyon tranzaksyon
- Konprann lang skrip nan blokchen
- Kalkile ak optimize frè tranzaksyon

---

## 6.1 Estrikti Tranzaksyon

Yon **tranzaksyon** se inite fondamantal aktivite nan yon blokchen, li reprezante yon transfè valè oswa done.

### Estrikti Tranzaksyon Bitkwen

```
┌─────────────────────────────────────────────────────────────┐
│                   TRANZAKSYON BITCOIN                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  VÈSYON (4 bayt)                                           │
│  └── Vèsyon fòma tranzaksyon                                │
│                                                              │
│  KANTITE ANTRE (VarInt)                                     │
│  └── Nonm antre                                             │
│                                                              │
│  ANTRE (Varyab)                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Antre 0:                                             │   │
│  │   ├── Hash TX Anvan (32 bayt)                       │   │
│  │   ├── Endèks Sòti Anvan (4 bayt)                    │   │
│  │   ├── Longè Skrip (VarInt)                           │   │
│  │   ├── ScriptSig (Varyab) - Skrip deblokyasyon        │   │
│  │   └── Sekans (4 bayt)                               │   │
│  │ Antre 1: ...                                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  KANTITE SÒTI (VarInt)                                      │
│  └── Nonm sòti                                              │
│                                                              │
│  SÒTI (Varyab)                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Sòti 0:                                              │   │
│  │   ├── Valè (8 bayt) - Montan an satoshis            │   │
│  │   ├── Longè Skrip (VarInt)                           │   │
│  │   └── ScriptPubKle (Varyab) - Skrip blokyasyon       │   │
│  │ Sòti 1: ...                                          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  LOCKTIME (4 bayt)                                         │
│  └── Lè/blòk pi bonè TX ka enkli                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Egzanp Tranzaksyon

```
Dekompozisyon Vre Tranzaksyon Bitkwen:

TX: 4a5e1e4baab89f3a32518a88c31bc87f618f76673e2cc77ab2127b7afdeda33b

┌────────────────────────────────────────────────────────────┐
│ Vèsyon: 1                                                   │
├────────────────────────────────────────────────────────────┤
│ Antre: 1                                                    │
│ ┌────────────────────────────────────────────────────────┐ │
│ │ TX Anvan: 0000...0000 (Coinbase - pa gen anvan)        │ │
│ │ Endèks Anvan: 0xFFFFFFFF                               │ │
│ │ ScriptSig: "The Times 03/Jan/2009..."                  │ │
│ │ Sekans: 0xFFFFFFFF                                     │ │
│ └────────────────────────────────────────────────────────┘ │
├────────────────────────────────────────────────────────────┤
│ Sòti: 1                                                     │
│ ┌────────────────────────────────────────────────────────┐ │
│ │ Valè: 50.00000000 BTC (5,000,000,000 satoshis)         │ │
│ │ ScriptPubKle: OP_CHECKSIG (P2PK)                       │ │
│ └────────────────────────────────────────────────────────┘ │
├────────────────────────────────────────────────────────────┤
│ Locktime: 0                                                 │
└────────────────────────────────────────────────────────────┘
```

### Estrikti Tranzaksyon Eteryòm

```
┌─────────────────────────────────────────────────────────────┐
│                  TRANZAKSYON ETHEREUM                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  NONCE                                                       │
│  └── Kantite tranzaksyon voyè a (anpeche rejwe)             │
│                                                              │
│  PRI GAS (Legacy) / MAKSIMÒM FRÈ PA GAS (EIP-1559)          │
│  └── Pri dispoze peye pa inite gaz                          │
│                                                              │
│  LIMIT GAS                                                   │
│  └── Maksimòm gaz dispoze konsome                           │
│                                                              │
│  DESTINASYON                                                 │
│  └── Adrès reseptè (nil pou kreyasyon kontra)               │
│                                                              │
│  VALÈ                                                        │
│  └── Montan ETH pou transfere (an Wei)                      │
│                                                              │
│  DONE                                                        │
│  └── Done antre (apèl kontra oswa kòd kreyasyon)            │
│                                                              │
│  V, R, S                                                     │
│  └── Konpozan siyati ECDSA                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6.2 Modèl UTXO vs Modèl Kont

blokchen itilize diferan modèl pou swiv pwopriyete ak balans.

### Modèl UTXO (Bitkwen)

**UTXO** (Unspent Tranzaksyon Rezilta - Sòti Tranzaksyon ki Pa Depanse) swiv "pyès monnen" endividyèl ki ka depanse.

```
Vizyalizasyon Modèl UTXO:

Alice resevwa pèman:
┌─────────────────────────────────────────────────────────────┐
│                      UTXO Alice                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  UTXO 1: 0.5 BTC (soti nan TX abc123, sòti 0)               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Bloke pou: Hash kle piblik Alice                    │   │
│  │ Estati: PA DEPANSE                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  UTXO 2: 1.2 BTC (soti nan TX def456, sòti 1)               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Bloke pou: Hash kle piblik Alice                    │   │
│  │ Estati: PA DEPANSE                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  UTXO 3: 0.3 BTC (soti nan TX ghi789, sòti 0)               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Bloke pou: Hash kle piblik Alice                    │   │
│  │ Estati: PA DEPANSE                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Balans Total: 0.5 + 1.2 + 0.3 = 2.0 BTC                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Depans UTXO

```
Alice vle voye 0.7 BTC bay Bob:

ANTRE (konsome UTXO):              SÒTI (kreye nouvo UTXO):
┌──────────────────────┐           ┌──────────────────────┐
│ UTXO 1: 0.5 BTC      │           │ Sòti 0: 0.7 BTC      │
│ (Alice)              │──────────▶│ (Pou Bob)            │
└──────────────────────┘           └──────────────────────┘
┌──────────────────────┐           ┌──────────────────────┐
│ UTXO 2: 0.3 BTC      │           │ Sòti 1: 0.099 BTC    │
│ (Alice)              │──────────▶│ (Rès pou Alice)      │
└──────────────────────┘           └──────────────────────┘

Total Antre:  0.5 + 0.3 = 0.8 BTC
Total Sòti:   0.7 + 0.099 = 0.799 BTC
Frè:          0.8 - 0.799 = 0.001 BTC (enplisit)

Apre tranzaksyon:
├── UTXO 1 & UTXO 2: Kounye a DEPANSE (retire nan ansanm UTXO)
├── Bob gen nouvo UTXO: 0.7 BTC
└── Alice gen nouvo UTXO: 0.099 BTC (rès)
```

### Modèl Kont (Eteryòm)

**Modèl kont** swiv balans dirèkteman, tankou yon kont labank.

```
Vizyalizasyon Modèl Kont:

┌─────────────────────────────────────────────────────────────┐
│                    ETA ETHEREUM                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Kont: 0x742d35...f4Ed71 (Alice)                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Balans: 2.5 ETH                                     │   │
│  │ Nonce: 42                                           │   │
│  │ Rasin Depo: 0x0000...                               │   │
│  │ Hash Kòd: 0x0000... (EOA - pa gen kòd)              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Kont: 0x1234...5678 (Bob)                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Balans: 1.0 ETH                                     │   │
│  │ Nonce: 15                                           │   │
│  │ Rasin Depo: 0x0000...                               │   │
│  │ Hash Kòd: 0x0000... (EOA - pa gen kòd)              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Kont: 0xContract... (Kontra Entèlijan)                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Balans: 100 ETH                                     │   │
│  │ Nonce: 1                                            │   │
│  │ Rasin Depo: 0x7f8a... (eta kontra)                  │   │
│  │ Hash Kòd: 0x4b2c... (bytecode kontra)               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Konparezon Modèl

```
┌────────────────────┬─────────────────────┬─────────────────────┐
│ Karakteristik      │ Modèl UTXO          │ Modèl Kont          │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Swiv balans        │ Som UTXO            │ Yon sèl balans      │
│ Tranzaksyon        │ Konsome UTXO        │ Dedwi montan        │
│                    │ antye               │                     │
│ Paralelizasyon     │ Pi fasil (pa gen    │ Pi difisil (eta     │
│                    │ eta pataje)         │ pataje)             │
│ Konfidansyalite    │ Pi bon (nouvo       │ Pi mal (menm        │
│                    │ adrès)              │ adrès)              │
│ Kontra entèlijan   │ Limite              │ Sipò konplè         │
│ Depo               │ Grandi ak UTXO      │ Fiks pa kont        │
│ Konpleksite        │ Pi wo pou itilizatè │ Pi ba pou itilizatè │
│ Itilize pa         │ Bitkwen, Litecoin,  │ Eteryòm, EOS,      │
│                    │ Cardano             │ Solana              │
└────────────────────┴─────────────────────┴─────────────────────┘
```

---

## 6.3 Validasyon Tranzaksyon

Tranzaksyon dwe valide anvan yo enkli nan yon blòk.

### Validasyon Tranzaksyon Bitkwen

```
┌─────────────────────────────────────────────────────────────┐
│             VALIDASYON TRANZAKSYON BITCOIN                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. VERIFIKASYON SENTAKS                                    │
│     ├── Tranzaksyon parse kòrèkteman                        │
│     ├── Omwen yon antre ak yon sòti                         │
│     ├── Gwosè nan limit                                     │
│     └── Valè yo pozitif                                     │
│                                                              │
│  2. VALIDASYON ANTRE                                        │
│     ├── UTXO referanse egziste                              │
│     ├── UTXO referanse pa depanse                           │
│     ├── ScriptSig + ScriptPubKle evalye a VRE              │
│     └── Siyati yo valid                                     │
│                                                              │
│  3. VALIDASYON SÒTI                                         │
│     ├── Valè sòti valid (≥0)                                │
│     ├── Total sòti ≤ total antre                            │
│     └── Pa gen sòti pousyè (anba minimòm)                   │
│                                                              │
│  4. VALIDASYON SKRIP                                        │
│     ├── Skrip yo estanda (si politik aplike)                │
│     ├── OP kòd yo valid                                     │
│     └── Egzekisyon skrip fini san erè                       │
│                                                              │
│  5. VERIFIKASYON MEMPOOL                                    │
│     ├── Pa gen double-depans ak tranzaksyon mempool         │
│     ├── Frè satisfè kondisyon minimòm                       │
│     └── Tranzaksyon pa deja nan mempool                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Validasyon Tranzaksyon Eteryòm

```
┌─────────────────────────────────────────────────────────────┐
│            VALIDASYON TRANZAKSYON ETHEREUM                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. VALIDITE ENTRINSÈK                                      │
│     ├── Kodaj RLP byen fòme                                 │
│     ├── Siyati valid                                        │
│     ├── Nonce matche ak nonce kont                          │
│     ├── Limit gaz ≥ gaz entrinsèk                           │
│     └── Balans voyè ≥ limit gaz × pri gaz + valè           │
│                                                              │
│  2. VALIDITE EGZEKISYON                                     │
│     ├── Voyè gen ase balans                                 │
│     ├── Limit gaz sifizan pou operasyon                     │
│     └── Apèl kontra pa anile                                │
│                                                              │
│  Kalkil Gaz Entrinsèk:                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Baz: 21,000 gaz                                     │   │
│  │ + 4 gaz pa byte zewo nan done                       │   │
│  │ + 16 gaz pa byte ki pa zewo nan done                │   │
│  │ + Kreyasyon kontra: 32,000 gaz                      │   │
│  │ + Kou lis aksè (EIP-2930)                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6.4 Lang Skrip

Skrip blokchen pèmèt kondisyon pwogramasyon pou depans.

### Bitkwen Script

**Bitkwen Script** se yon lang baze sou pil, ki pa Turing konplè.

```
Pwopriyete Bitkwen Script:
┌─────────────────────────────────────────────────────────────┐
│ • Egzekisyon baze sou pil                                    │
│ • Pa gen bouk (limite entansyonèlman)                        │
│ • ~100 opcode                                                │
│ • Egzekite gòch a dwat                                       │
│ • Rezilta: VRE (tèt pil ki pa zewo) oswa FO                  │
└─────────────────────────────────────────────────────────────┘
```

### Tip Skrip Komen

#### P2PKH (Pay-to-Piblik-Kle-Hash)

Tip skrip Bitkwen ki pi komen.

```
Egzekisyon Skrip P2PKH:

ScriptPubKle (Skrip Blokyasyon):
OP_DUP OP_HASH160 <PubKleHash> OP_EQUALVERIFY OP_CHECKSIG

ScriptSig (Skrip Deblokyasyon):
<Siyati> <PiblikKle>

Egzekisyon Konbine:
┌─────────────────────────────────────────────────────────────┐
│ Pil                          │ Operasyon                    │
├─────────────────────────────────────────────────────────────┤
│ []                           │ Kòmanse                      │
│ [Sig]                        │ Pouse <Siyati>            │
│ [Sig, PubKle]                │ Pouse <PiblikKle>            │
│ [Sig, PubKle, PubKle]        │ OP_DUP                       │
│ [Sig, PubKle, PubKleHash]    │ OP_HASH160                   │
│ [Sig, PubKle, PKHash, PKHash]│ Pouse <PubKleHash>           │
│ [Sig, PubKle]                │ OP_EQUALVERIFY (tcheke hash) │
│ [VRE]                        │ OP_CHECKSIG (verifye sig)    │
└─────────────────────────────────────────────────────────────┘
Rezilta: VRE - Tranzaksyon valid
```

#### P2SH (Pay-to-Script-Hash)

Pèmèt skrip konplèks ak adrès senp.

```
Estrikti P2SH:

ScriptPubKle:
OP_HASH160 <ScriptHash> OP_EQUAL

ScriptSig:
<Siyatis...> <RedeemScript>

Pwosesis Validasyon:
1. Hash RedeemScript la
2. Tcheke hash matche ak ScriptPubKle
3. Egzekite RedeemScript ak siyati bay yo

Egzanp - Multisig 2-de-3:
RedeemScript: OP_2 <PubKle1> <PubKle2> <PubKle3> OP_3 OP_CHECKMULTISIG
ScriptSig: OP_0 <Sig1> <Sig2> <RedeemScript>
```

#### P2WPKH (Pay-to-Witness-Piblik-Kle-Hash) - SegWit

```
SegWit P2WPKH:

ScriptPubKle:
OP_0 <20-byte-hash>

Temwen:
<Siyati> <PiblikKle>

Avantaj:
├── Tranzaksyon pi piti
├── Frè pi ba
├── Ranje pwoblèm maleabilite tranzaksyon
└── Pèmèt Rezo Lightning
```

### Opcode Komen

```
┌────────────────────┬───────────────────────────────────────────┐
│ Opcode             │ Deskripsyon                               │
├────────────────────┼───────────────────────────────────────────┤
│ OP_DUP             │ Diplike eleman tèt pil                    │
│ OP_HASH160         │ SHA256 epi RIPEMD160                      │
│ OP_EQUALVERIFY     │ Tcheke egalite, echwe si fo               │
│ OP_CHECKSIG        │ Verifye siyati kont kle piblik            │
│ OP_CHECKMULTISIG   │ Verifye plizyè siyati                     │
│ OP_IF/OP_ELSE      │ Egzekisyon kondisyonèl                    │
│ OP_RETURN          │ Make sòti kòm pa ka depanse (depo done)   │
│ OP_CHECKLOCKTIMEVERIFY │ Tranzaksyon bloke nan lè              │
│ OP_CHECKSEQUENCEVERIFY │ Blokaj lè relatif                     │
└────────────────────┴───────────────────────────────────────────┘
```

---

## 6.5 Frè Tranzaksyon ak Gaz

Frè ankouraje minè/validatè pou enkli tranzaksyon.

### Frè Bitkwen

```
Kalkil Frè Bitkwen:

Frè = Gwosè Tranzaksyon (vBayt) × To Frè (sat/vB)

Konpozan Gwosè Tranzaksyon:
┌────────────────────────────────────────────────────────────┐
│ Antre (P2PKH): ~148 bayt chak                              │
│ Sòti (P2PKH): ~34 bayt chak                                │
│ Ogmantasyon: ~10 bayt                                      │
│                                                             │
│ Egzanp: 2 antre, 2 sòti                                     │
│ Gwosè: 10 + (2 × 148) + (2 × 34) = 374 bayt               │
│                                                             │
│ A 20 sat/vB: 374 × 20 = 7,480 satoshis ≈ $3.00             │
└────────────────────────────────────────────────────────────┘

Priyorite To Frè:
┌──────────────────────┬─────────────────────────────────────┐
│ To Frè (sat/vB)      │ Tan Konfimasyon                     │
├──────────────────────┼─────────────────────────────────────┤
│ 1-5                  │ Jou a semèn (priyorite ba)          │
│ 10-20                │ ~1-6 blòk (~1 èdtan)                │
│ 30-50                │ ~1-2 blòk (~20 minit)               │
│ 50+                  │ Pwochen blòk (~10 minit)            │
└──────────────────────┴─────────────────────────────────────┘
```

### Gaz Eteryòm

```
Sistèm Gaz Eteryòm:

┌─────────────────────────────────────────────────────────────┐
│                    MODÈL FRÈ EIP-1559                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Frè Total = Gaz Itilize × (Frè Baz + Frè Priyorite)        │
│                                                              │
│  FRÈ BAZ:                                                   │
│  ├── Defini pa pwotokòl                                     │
│  ├── Ajiste baze sou ranpli blòk                            │
│  ├── Ogmante lè blòk >50% plen                              │
│  ├── Diminye lè blòk <50% plen                              │
│  └── BOULE (pa peye bay validatè)                           │
│                                                              │
│  FRÈ PRIYORITE (POUBWA):                                    │
│  ├── Defini pa itilizatè                                    │
│  ├── Peye bay validatè                                      │
│  └── Ankouraje inklizyon pi rapid                           │
│                                                              │
│  MAKSIMÒM FRÈ:                                              │
│  └── Maksimòm itilizatè dispoze peye pa gaz                 │
│                                                              │
│  Ranbousman = (Max Frè - Frè Baz - Frè Priyorite) × Gaz    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Kou Gaz pa Operasyon

```
Kou Gaz Eteryòm:

┌─────────────────────────────────────────────────────────────┐
│ Operasyon                         │ Kou Gaz                 │
├───────────────────────────────────┼─────────────────────────┤
│ Baz tranzaksyon                   │ 21,000                  │
│ Kreyasyon kontra                  │ 32,000 + depo kòd       │
│ Depo (nouvo plas)                 │ 20,000                  │
│ Depo (modifye egzistan)           │ 5,000                   │
│ Depo (zewo a non-zewo)            │ 20,000                  │
│ Depo (non-zewo a zewo)            │ Ranbousman 15,000       │
│ Ekspansyon memwa                  │ 3 pa mo                 │
│ SHA3/Keccak256                    │ 30 + 6 pa mo            │
│ Apèl ekstèn                       │ 2,600 (frèt) / 100 (cho)│
│ Operasyon LOG                     │ 375 + 375 pa sijè       │
│ SELFDESTRUCT                      │ 5,000 (ranbousman posib)│
└───────────────────────────────────┴─────────────────────────┘
```

### Estrateji Optimizasyon Frè

```
Konsèy Optimizasyon Frè:

┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  BITCOIN:                                                   │
│  ├── Itilize adrès SegWit (pwa pi ba)                       │
│  ├── Batch plizyè pèman nan yon sèl tranzaksyon             │
│  ├── Itilize seleksyon pyès pou minimize antre              │
│  ├── Planifye tranzaksyon pandan peryòd frè ba              │
│  └── Konsidere Lightning pou ti pèman                       │
│                                                              │
│  ETHEREUM:                                                  │
│  ├── Itilize calldone olye depo lè posib                    │
│  ├── Pake varyab nan yon sèl plas depo                      │
│  ├── Itilize evènman olye depo pou log                      │
│  ├── Batch operasyon pou amòti kou baz                      │
│  ├── Fikse max frè ak espas anlè frè baz                    │
│  └── Itilize solisyon Kouch 2 pou tranzaksyon frekant       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6.6 Rezime Chapit

### Pwen Kle

1. **Estrikti tranzaksyon diferan** ant Bitkwen (baze sou UTXO) ak Eteryòm (baze sou kont), chak gen avantaj distenk.

2. **Modèl UTXO** swiv "pyès monnen" diskrè ki dwe konsome antye, pandan **modèl kont** kenbe balans kouri.

3. **Validasyon tranzaksyon** enplike plizyè verifikasyon pou sentaks, siyati, skrip, ak règ ekonomik.

4. **Bitkwen Script** pèmèt kondisyon depans pwogramasyon atravè yon lang senp, sekirize baze sou pil.

5. **Mekanis frè** (mache frè Bitkwen ak EIP-1559 Eteryòm) ankouraje inklizyon tranzaksyon epi jere konjesyon rezo.

### Tèm Kle

- **UTXO**: Sòti Tranzaksyon ki Pa Depanse
- **ScriptPubKle**: Skrip blokyasyon (sòti)
- **ScriptSig**: Skrip deblokyasyon (antre)
- **P2PKH**: Pay-to-Piblik-Kle-Hash
- **P2SH**: Pay-to-Script-Hash
- **SegWit**: Segregated Witness
- **Gaz**: Inite kalkil Eteryòm
- **Frè Baz**: Frè minimòm detèmine pa pwotokòl (EIP-1559)
- **Frè Priyorite**: Poubwa itilizatè bay validatè

### Kesyon Revizyon

1. Ki diferans prensipal ant modèl UTXO ak modèl kont?
2. Pase atravè egzekisyon yon skrip P2PKH.
3. Poukisa Bitkwen Script entansyonèlman pa Turing konplè?
4. Kijan EIP-1559 amelyore frè Eteryòm ansyen?
5. Ki sa ki detèmine gwosè (epi frè) yon tranzaksyon Bitkwen?

### Lekti Adisyonèl

- Antonopoulos, A. "Mastering Bitkwen" Chapit 6: Tranzaksyon
- Bitkwen Wiki: Script
- Papye Jòn Eteryòm: Egzekisyon Tranzaksyon
- Spesifikasyon EIP-1559

---

*Chapit Anvan: [Chapit 5: Estrikti Blòk ak Mekanis Chèn](chapit05-estrikti-blòk.md)*

*Pwochen Chapit: [Chapit 7: Kontra Entèlijan](chapit07-kontra-entèlijan.md)*
