# Kominote TWOKECRYPTO

# Chapit 2: Fondasyon Kriptografik

## Objektif Aprantisaj
Nan fen chapit sa a, ou pral kapab:
- Konprann wòl kriptografi nan sekirite blokchen
- Eksplike kijan fonksyon hash travay epi poukisa yo esansyèl
- Dekri kriptografi kle piblik ak aplikasyon li yo
- Konprann siyati dijital ak enpòtans yo
- Eksplike pyebwa Merkle ak wòl yo nan efikasite blokchen

---

## 2.1 Entwodiksyon nan Kriptografi

**Kriptografi** se pratik ak etid teknik pou kominikasyon sekirize nan prezans advèsè. Mo a soti nan grèk "kryptos" (kache) ak "graphein" (ekri). Nan blokchen, kriptografi bay fondasyon matematik pou sekirite, konfidansyalite, ak konfyans.

### Yon Ti Istwa

Kriptografi gen rasin ansyen:
- **Chif Seza** (100 BC): Ranplasman lèt senp
- **Machin Enigma** (Dezyèm Gè Mondyal): Chifraj mekanik
- **Kriptografi Kle Piblik** (1976): Chifraj asimetrik revolisyonè
- **Kriptografi Modèn**: Algorit matematik ki pwoteje sistèm dijital

### Tip Kriptografi

```
Kriptografi
    │
    ├── Simetrik (Menm kle pou chifre/dechifre)
    │   └── AES, DES, ChaCha20
    │
    ├── Asimetrik (Pè kle Piblik/Prive)
    │   └── RSA, ECC, Ed25519
    │
    └── Fonksyon Hash (Transfòmasyon yon direksyon)
        └── SHA-256, Keccak-256, BLAKE2
```

### Kriptografi nan Blokchen

Blokchen itilize kriptografi pou:
1. **Entegrite Done**: Asire done pa t manipile
2. **Otantifikasyon**: Verifye idantite moun ki siyen tranzaksyon
3. **Non-repidyasyon**: Anpeche demanti aksyon ki fèt
4. **Lyen Blòk yo**: Kreye estrikti chèn nan

---

## 2.2 Fonksyon Hash

Yon **fonksyon hash** se yon algorit matematik ki konvèti done antre nenpòt gwosè nan yon rezilta gwosè fiks yo rele yon **hash**, **digest**, oswa **anprent dijital**.

### Pwopriyete Fonksyon Hash Kriptografik

Pou yon fonksyon hash sekirize kriptografikman, li dwe gen pwopriyete sa yo:

#### 1. Detèminis
Menm antre a toujou bay menm rezilta a.

```
Antre: "Bonjou, Mond!"
SHA-256: dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f

(Hash sa a ap idantik chak fwa pou egzakteman antre sa a)
```

#### 2. Gwosè Rezilta Fiks
Kèlkeswa gwosè antre a, rezilta a toujou menm longè.

```
Rezilta SHA-256: Toujou 256 bit (64 karaktè egzadesimal)

Antre: "Alo"
Hash:  3639efcd08abb273b1619e82e78c29a7df02c1051b1820e99fc395dcaa3326b8

Antre: [Tout kontni Lagè ak Lapè]
Hash:  a7f5f35426b927411fc9231b56382173da89c78f8f9e0c2c0e15d7839e9e4c41
```

#### 3. Rezistans Pre-imaj (Yon Direksyon)
Si yo ba ou yon hash, li dwe enposib nan kalkil pou jwenn antre orijinal la.

```
Hash: 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
Antre: ??? (Pratikman enposib pou ranvèse)
```

#### 4. Rezistans Kolizyon
Li dwe ekstrèmman difisil pou jwenn de antre diferan ki bay menm hash la.

```
Ideyal: Pa gen de antre ki pwodui menm rezilta
Reyalite: Kolizyon egziste matematisman men yo enposib pou jwenn nan kalkil
```

#### 5. Efè Avalanch
Yon ti chanjman nan antre pwodui yon rezilta dramatikman diferan.

```
Antre: "Bonjou"
Hash:  185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969

Antre: "bonjou" (sèlman 'b' miniskil)
Hash:  2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824

(Konplètman diferan malgre yon sèl karaktè chanje)
```

### SHA-256: Estanda Bitkwen

**SHA-256** (Algoritm Hash Sekirize 256-bit) se fonksyon hash ki itilize nan Bitkwen ak anpil lòt blokchen.

```
Algoritm: SHA-256
Gwosè Antre: Nenpòt
Gwosè Rezilta: 256 bit (32 byte)
Fòma Rezilta: 64 karaktè egzadesimal
```

#### Kijan SHA-256 Travay (Senplifye)

```
┌─────────────────────────────────────────────────────────────┐
│                       Pwosesis SHA-256                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Mesaj Antre                                                 │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────┐                                            │
│  │  Ranpli     │ Ajoute bit pou fè mesaj miltip 512         │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Analize nan │ Divize nan blòk 512-bit                    │
│  │   Blòk      │                                            │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Inisyalize  │ Etabli valè hash inisyal (H0-H7)           │
│  │   Valè      │                                            │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                            │
│  │ 64 Wonn     │ Fonksyon konpresyon ak konstan             │
│  │    de       │ Operasyon bit-a-bit: AND, OR, XOR, NOT     │
│  │ Kalkil      │ Adisyon modulo 2^32                        │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  Rezilta Hash 256-bit                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Lòt Fonksyon Hash nan Blokchen

| Fonksyon Hash | Gwosè Rezilta | Itilize Pa |
|--------------|-------------|---------|
| SHA-256 | 256 bit | Bitkwen, Bitkwen Cash |
| Keccak-256 | 256 bit | Eteryòm |
| RIPEMD-160 | 160 bit | Bitkwen (adrès) |
| SHA-3 | Varyab | Divès chèn pi nouvo |
| BLAKE2 | Varyab | Zcash, Nano |
| Scrypt | Varyab | Litecoin, Dogecoin |

### Fonksyon Hash nan Blokchen

1. **Hash Blòk**: Kreye idantifyan inik pou blòk yo
2. **Prèv Travay**: Jwenn hash ki satisfè sib difikilte
3. **Jenerasyon Adrès**: Derive adrès nan kle piblik
4. **Pyebwa Merkle**: Verifye efikasman enklizyon tranzaksyon
5. **Entegrite Done**: Detekte nenpòt chanjman nan done ki estoke

---

## 2.3 Kriptografi Kle Piblik

**Kriptografi kle piblik** (yo rele tou **kriptografi asimetrik**) itilize pè kle ki lye matematisman: yon **kle piblik** ki ka pataje ouvètman, ak yon **kle prive** ki dwe rete sekrè.

### Konsèp Pè Kle a

```
┌─────────────────────────────────────────────────────────────┐
│                    Jenerasyon Pè Kle                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│         Nimewo Owaza                                         │
│              │                                               │
│              ▼                                               │
│    ┌─────────────────┐                                      │
│    │  Kle Prive      │ ← Kenbe SEKRÈ!                       │
│    │  (256 bit)      │                                      │
│    └────────┬────────┘                                      │
│             │                                                │
│             │ Derivasyon                                     │
│             │ Matematik                                      │
│             │ (Yon direksyon)                                │
│             ▼                                                │
│    ┌─────────────────┐                                      │
│    │  Kle Piblik     │ ← Pataje libreman                    │
│    │  (512 bit)      │                                      │
│    └─────────────────┘                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Kijan Li Fonksyone

Sekirite kriptografi kle piblik depann sou pwoblèm matematik ki:
- **Fasil nan yon direksyon**: Miltipliye de gwo nonm premye
- **Difisil pou fè anvè**: Faktè pwodui a retounen nan premye yo

### Kriptografi Koub Eliptik (ECC)

Pifò blokchen itilize **Kriptografi Koub Eliptik** olye RSA paske li bay sekirite ekivalan ak gwosè kle pi piti anpil.

```
Sekirite Level Comparison:
┌──────────────┬──────────────┬──────────────┐
│ Sekirite     │ RSA Kle Gwosè │ ECC Kle Gwosè │
├──────────────┼──────────────┼──────────────┤
│ 80 bits      │ 1024 bits    │ 160 bits     │
│ 112 bits     │ 2048 bits    │ 224 bits     │
│ 128 bits     │ 3072 bits    │ 256 bits     │
│ 256 bits     │ 15360 bits   │ 512 bits     │
└──────────────┴──────────────┴──────────────┘
```

#### Koub secp256k1

Bitkwen ak Eteryòm itilize koub eliptik **secp256k1**:

```
Curve equation: y² = x³ + 7 (mod p)
Where p = 2²⁵⁶ - 2³² - 977

Generator point G: A espesifik point sou curve
Prive kle (k): A owaza 256-bit number
Piblik kle (K): k × G (point multiplication)
```

### Soti nan Kle Prive pou rive nan Adrès

```
┌────────────────────────────────────────────────────────────────┐
│                    Adrès Generation                           │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Prive Kle (256 bits)                                        │
│  e.g., 0x1234567890abcdef...                                   │
│         │                                                       │
│         │ Elliptic Curve Multiplication                        │
│         ▼                                                       │
│  Piblik Kle (512 bits - uncompressed)                          │
│  e.g., 04 + X coordinate + Y coordinate                        │
│         │                                                       │
│         │ SHA-256 + RIPEMD-160 (Bitkwen)                       │
│         │ Keccak-256 (Eteryòm)                                │
│         ▼                                                       │
│  Piblik Kle Hash                                                │
│         │                                                       │
│         │ Add version byte + Checksum                          │
│         │ Base58Check encoding (Bitkwen)                       │
│         │ Add "0x" prefix (Eteryòm)                           │
│         ▼                                                       │
│  Adrès                                                        │
│  Bitkwen: 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa                   │
│  Eteryòm: 0x742d35Cc6634C0532925a3b844Bc9e7595f4Ed71          │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 2.4 Siyati Dijital

Yon **siyati dijital** se yon metòd matematik pou verifye otantisite ak entegrite mesaj oswa dokiman dijital. Nan blokchen, siyati dijital pwouve ke yon tranzaksyon te otorize pa pwopriyetè kle prive a.

### Pwosesis Siyati a

```
┌─────────────────────────────────────────────────────────────┐
│                    Dijital Siyati                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SIGNING (by sender):                                        │
│                                                              │
│  Tranzaksyon Data ──────┐                                    │
│                         │                                    │
│                         ▼                                    │
│                    ┌─────────┐                               │
│                    │  Hash   │                               │
│                    └────┬────┘                               │
│                         │                                    │
│                         ▼                                    │
│                   Message Hash                               │
│                         │                                    │
│  Prive Kle ──────────►│                                    │
│                         │                                    │
│                         ▼                                    │
│                  ┌────────────┐                              │
│                  │ Sign ak  │                              │
│                  │  ECDSA     │                              │
│                  └─────┬──────┘                              │
│                        │                                     │
│                        ▼                                     │
│                   Siyati (r, s)                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Pwosesis Verifikasyon an

```
┌─────────────────────────────────────────────────────────────┐
│                 Siyati Verification                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  VERIFICATION (by anyone):                                   │
│                                                              │
│  Tranzaksyon Data                                            │
│         │                                                    │
│         ▼                                                    │
│    ┌─────────┐                                              │
│    │  Hash   │                                              │
│    └────┬────┘                                              │
│         │                                                    │
│         ▼                                                    │
│   Message Hash ──────────┐                                   │
│                          │                                   │
│   Siyati (r, s) ─────►│                                   │
│                          │                                   │
│   Piblik Kle ───────────►│                                   │
│                          │                                   │
│                          ▼                                   │
│                   ┌────────────┐                             │
│                   │  Verify    │                             │
│                   │   ECDSA    │                             │
│                   └─────┬──────┘                             │
│                         │                                    │
│                         ▼                                    │
│                   Valid / Invalid                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### ECDSA (Elliptic Curve Dijital Siyati Algoritm)

ECDSA se algorit siyati ki pi komen nan blokchen:

```
Siyati Generation:
1. Generate owaza number k
2. Calculate point (x, y) = k × G
3. r = x mod n
4. s = k⁻¹(hash + r × priveKle) mod n
5. Siyati = (r, s)

Siyati Verification:
1. Calculate u1 = hash × s⁻¹ mod n
2. Calculate u2 = r × s⁻¹ mod n
3. Calculate point (x, y) = u1 × G + u2 × PiblikKle
4. Valid if x mod n = r
```

### Pwopriyete Siyati Dijital

| Pwopriyete | Deskripsyon |
|----------|-------------|
| **Otantifikasyon** | Pwouve moun ki siyen an posede kle prive a |
| **Entegrite** | Nenpòt chanjman nan mesaj la anile siyati a |
| **Non-repidiasyon** | Moun ki siyen an pa ka nye li te siyen |
| **Inik pa mesaj** | Menm kle pwodui siyati diferan pou mesaj diferan |

### Siyati Schnorr

**Siyati Schnorr** se yon altènativ pou ECDSA ak plizyè avantaj:
- **Gwosè pi piti**: Siyati pi konpak
- **Agregasyon siyati**: Plizyè siyati ka konbine nan yon sèl
- **Sekirite ki ka pwouve**: Baze sou difikilte pwoblèm logarit diskrè

Bitkwen te ajoute sipò siyati Schnorr ak mizajou Taproot nan 2021.

---

## 2.5 Pyebwa Merkles

Yon **pyebwa Merkle** (oswa pyebwa hash) se yon estrikti done ki itilize nan blokchen pou verifye efikasman ak an sekirite gwo ansanm done. Li pote non Ralph Merkle ki te patante li an 1979.

### Estrikti yon Pyebwa Merkle

```
                        Rasin Merkle
                    ┌───────┴───────┐
                    │   Hash(AB+CD)  │
                    └───────┬───────┘
                            │
            ┌───────────────┴───────────────┐
            │                               │
      ┌─────┴─────┐                   ┌─────┴─────┐
      │  Hash(AB) │                   │  Hash(CD) │
      └─────┬─────┘                   └─────┬─────┘
            │                               │
     ┌──────┴──────┐                 ┌──────┴──────┐
     │             │                 │             │
┌────┴────┐  ┌────┴────┐       ┌────┴────┐  ┌────┴────┐
│ Hash(A) │  │ Hash(B) │       │ Hash(C) │  │ Hash(D) │
└────┬────┘  └────┬────┘       └────┬────┘  └────┬────┘
     │            │                 │            │
     │            │                 │            │
   Tx A         Tx B              Tx C         Tx D
```

### Kijan Pyebwa Merkles Travay

1. **Nè fèy**: Hash chak tranzaksyon endividyèlman
2. **Nè paran**: Konkatene epi hash pè hash timoun yo
3. **Kontinye monte**: Repete jiska rive nan yon sèl hash rasin
4. **Rasin Merkle**: Yon sèl hash ki reprezante tout tranzaksyon yo

### Prèv Merkle

Yon **prèv Merkle** pèmèt verifikasyon ke yon tranzaksyon espesifik enkli nan yon blòk san telechaje tout tranzaksyon yo.

```
To prove Tx B se nan tree:
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  Sèlman need:                                                  │
│  • Hash(A) - sibling at leaf level                          │
│  • Hash(CD) - sibling at branch level                       │
│  • Hash(B) - computed from Tx B                             │
│                                                              │
│  Verification:                                               │
│  1. Hash(B) = hash(Tx B)                                    │
│  2. Hash(AB) = hash(Hash(A) + Hash(B))                      │
│  3. Root = hash(Hash(AB) + Hash(CD))                        │
│  4. Compare ak stored rasin Merkle                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Avantaj Pyebwa Merkles

| Avantaj | Eksplikasyon |
|---------|-------------|
| **Efikasite** | Verifye enklizyon tranzaksyon nan tan O(log n) |
| **Kliyan lejè** | Nè SPV bezwen sèlman antèt blòk |
| **Deteksyon manipilasyon** | Nenpòt chanjman chanje rasin Merkle a |
| **Hash paralèl** | Estrikti pyebwa pèmèt kalkil konkouran |
| **Ekonomi bandwidth** | Pa bezwen telechaje blòk konplè pou verifikasyon |

### Pyebwa Merkles nan Bitkwen vs Eteryòm

**Bitkwen**: Itilize yon pyebwa Merkle senp pou tranzaksyon nan chak blòk.

**Eteryòm**: Itilize twa Merkle Patricia Tries:
- **Eta trie**: Tout eta kont yo
- **Tranzaksyon trie**: Tranzaksyon blòk
- **Receipt trie**: Resi/log tranzaksyon

```
Eteryòm Blòk Antèt:
┌────────────────────────────────────┐
│ parentHash                          │
│ etaRoot      ◄── Eta Trie      │
│ tranzaksyonRoot ◄── Tranzaksyon Trie│
│ receiptsRoot   ◄── Receipts Trie   │
│ ...                                 │
└────────────────────────────────────┘
```

---

## 2.6 Rezime Chapit la

### Pwen Kle yo

1. **Kriptografi fondamantal** pou sekirite blokchen, li bay garanti matematik ki fè sistèm desantralize yo posib.

2. **Fonksyon hash** kreye anprent inik done ak pwopriyete esansyèl pou blokchen: detèminis, rezilta fiks, kalkil yon direksyon, ak rezistans kolizyon.

3. **Kriptografi kle piblik** pèmèt tranzaksyon sekirize atravè pè kle ki lye matematisman, ki pèmèt verifikasyon piblik san ekspoze kle prive.

4. **Siyati dijital** pwouve otantisite tranzaksyon epi anpeche repidiasyon, ki pèmèt transfè valè san konfyans.

5. **pyebwa Merkles** òganize done tranzaksyon efikasman, ki pèmèt verifikasyon rapid san telechajman done konplè.

### Tèm Kle yo

- **Fonksyon Hash**: Algorit ki konvèti antre nan rezilta gwosè fiks
- **SHA-256**: Fonksyon hash 256-bit ki itilize nan Bitkwen
- **Kle Piblik**: Kle ki ka pataje ki derive nan kle prive
- **Kle Prive**: Kle sekrè pou siyen tranzaksyon
- **Siyati Dijital**: Prèv kriptografik otantisite
- **ECDSA**: Elliptic Curve Dijital Siyati Algoritm
- **Pyebwa Merkle**: Estrikti yerarchik hash
- **Rasin Merkle**: Yon sèl hash ki reprezante tout done nan pyebwa

### Kesyon Revizyon

1. Ki senk pwopriyete esansyèl yon fonksyon hash kriptografik?
2. Poukisa blokchen itilize ECC olye RSA?
3. Kijan yon siyati dijital bay non-repidiasyon?
4. Ki enfòmasyon ou bezwen pou verifye yon prèv Merkle?
5. Poukisa ou pa ka derive yon kle prive nan yon kle piblik?

### Egzèsis Pratik

1. Itilize yon kalkilatè SHA-256 sou entènèt pou hash diferan antre epi obsève efè avalanch la.
2. Jenere yon adrès Bitkwen nan yon kle prive lè ou itilize yon zouti tankou jeneratè BIP39 Ian Coleman.
3. Vizyalize yon pyebwa Merkle ak yon ti ansanm tranzaksyon.

### Lekti Apwofondi

- Menezes, A., van Oorschot, P., & Vanstone, S. "Handbook de Applied Cryptography"
- Katz, J. & Lindell, Y. "Introduction nan Modern Cryptography"
- Dokimantasyon Devlopè Bitkwen: Cryptographic Primitives

---

*Chapit Anvan: [Chapit 1: Entwodiksyon nan blokchen](chapit01-entwodiksyon.md)*

*Pwochen Chapit: [Chapit 3: Baz Sistèm Distribye](chapit03-sistèm-distribye.md)*
