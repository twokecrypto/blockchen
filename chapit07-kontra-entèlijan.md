# Kominote TWOKECRYPTO

# Chapit 7: Kontra Entèlijan

## Objektif Aprantisaj
Lè ou fini chapit sa a, ou pral kapab:
- Defini kontra entèlijan epi konprann kapasite yo
- Konpare diferan platfòm kontra entèlijan
- Ekri kòd Solidity debaz pou kontra entèlijan
- Idantifye vilnerabilite sekirite komen
- Konprann pwosesis tès ak deployman

---

## 7.1 Ki sa ki Kontra Entèlijan?

Yon **kontra entèlijan** se yon pwogram ki egzekite tèt li ki estoke sou yon blokchen ki otomatikman aplike tèm yon akò lè kondisyon predetèmine satisfè.

### Konsèp la

```
┌─────────────────────────────────────────────────────────────┐
│                    KONSÈP KONTRA ENTÈLIJAN                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Kontra Tradisyonèl:                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Alice ak Bob dakò:                                  │   │
│  │ "Alice peye Bob $100 si Ekip X genyen jwèt la"     │   │
│  │                                                      │   │
│  │ Bezwen: Avoka, tribinal, konfyans, ranfòsman       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Kontra Entèlijan:                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ if (oracle.getWinner() == "Team X") {               │   │
│  │     transfer(bob, alice.deposit);                    │   │
│  │ } else {                                             │   │
│  │     transfer(alice, alice.deposit);                  │   │
│  │ }                                                    │   │
│  │                                                      │   │
│  │ Bezwen: Kòd, blokchen, oracle                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Pwopriyete Kontra Entèlijan

| Pwopriyete | Deskripsyon |
|------------|-------------|
| **Imutab** | Yon fwa deplwaye, kòd pa ka chanje |
| **Detèminis** | Menm antre toujou pwodui menm sòti |
| **Transparan** | Kòd piblikman vizib epi ka verifye |
| **Otonòm** | Egzekite otomatikman lè deklanche |
| **San Konfyans** | Pa bezwen fè konfyans kontrepati |
| **San Pèmisyon** | Nenpòt moun ka entèraji ak kontra piblik |

### Sik Vi Kontra Entèlijan

```
Sik Vi Kontra Entèlijan:

┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  1. DEVLOPMAN                                                 │
│     │                                                         │
│     │  Ekri kòd kontra (Solidity, Vyper, elatriye)           │
│     │  Teste lokalman ak sou testnet                          │
│     ▼                                                         │
│  2. KONPILASYON                                               │
│     │                                                         │
│     │  Kòd Sous → Konpilatè → Bytecode + ABI                 │
│     ▼                                                         │
│  3. DEPLOYMAN                                                 │
│     │                                                         │
│     │  Kreye tranzaksyon deployman                            │
│     │  Bytecode estoke sou blokchen                         │
│     │  Kontra resevwa adrès inik                              │
│     ▼                                                         │
│  4. ENTÈRAKSYON                                               │
│     │                                                         │
│     │  Itilizatè voye tranzaksyon bay adrès kontra           │
│     │  Kontra egzekite epi mete ajou eta                      │
│     │  Evènman emèt pou endeksasyon andeyò chèn               │
│     ▼                                                         │
│  5. TÈMINASYON (Opsyonèl)                                     │
│     │                                                         │
│     │  Self-destruct (abandone) oswa                          │
│     │  Mekanis pòz oswa                                       │
│     │  Amelyorasyon proxy                                     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## 7.2 Platfòm Kontra Entèlijan

### Konparezon Platfòm

```
┌────────────────────────────────────────────────────────────────────────┐
│                    PLATFÒM KONTRA ENTÈLIJAN                             │
├────────────────┬───────────────┬────────────────┬──────────────────────┤
│ Platfòm        │ Lang          │ VM/Runtime     │ Karakteristik Kle    │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Eteryòm       │ Solidity,     │ EVM            │ Pi gwo ekosistèm,    │
│                │ Vyper         │                │ plis zouti           │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Solana         │ Rust, C       │ Sealevel       │ Gwo debi,            │
│                │               │ (BPF)          │ egzekisyon paralèl   │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Cardano        │ Plutus        │ Extended UTXO  │ Verifikasyon fòmèl,  │
│                │ (Haskell)     │                │ apwòch akademik      │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Polkadot       │ ink! (Rust)   │ WASM           │ Entèoperabilite,     │
│                │               │                │ parachain            │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Avalanche      │ Solidity      │ EVM            │ Subnet, fini         │
│                │               │ konpatib       │ rapid                │
├────────────────┼───────────────┼────────────────┼──────────────────────┤
│ Near           │ Rust,         │ WASM           │ Fragmentasyon,            │
│                │ AssemblyScript│                │ non lizib pou moun   │
└────────────────┴───────────────┴────────────────┴──────────────────────┘
```

### Machin Vityèl Eteryòm (EVM)

```
Achitekti EVM:

┌─────────────────────────────────────────────────────────────┐
│                    MACHIN VITYÈL ETHEREUM                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │      PIL        │    │     MEMWA       │                │
│  │  Mo 256-bit     │    │  Adrese pa byte │                │
│  │  Maks 1024 atik │    │  Ka elaji       │                │
│  │  LIFO           │    │  Volatil        │                │
│  └─────────────────┘    └─────────────────┘                │
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │    DEPO         │    │      KÒD        │                │
│  │  Kle-valè       │    │  Imutab         │                │
│  │  Pèsistan       │    │  Bytecode       │                │
│  │  256-bit → 256  │    │                 │                │
│  └─────────────────┘    └─────────────────┘                │
│                                                              │
│  Kontèks Egzekisyon:                                        │
│  ├── msg.sender: Inisyatè tranzaksyon/apèl                 │
│  ├── msg.value: ETH voye ak apèl                           │
│  ├── tx.origin: Voyè orijinal tranzaksyon                  │
│  ├── blòk.number: Nimewo blòk aktyèl                      │
│  ├── blòk.mak tan: Mak Tan blòk aktyèl                │
│  └── gasleft(): Gaz ki rete                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7.3 Baz Pwogramasyon Solidity

**Solidity** se lang prensipal pou kontra entèlijan Eteryòm.

### Estrikti Kontra

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

// Deklarasyon enpòtasyon
import "@openzeppelin/contracts/jeton/ERC20/ERC20.sol";

// Definisyon kontra
contract SimpleDepo {
    // Varyab eta
    uint256 prive storedValue;
    adrès piblik owner;
    mapping(adrès => uint256) piblik balances;

    // Evènman
    event ValueChanged(uint256 oldValue, uint256 newValue);

    // Modifikatè
    modifier sèlmanOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    // Konstriktè
    constructor() {
        owner = msg.sender;
    }

    // Fonksyon
    function setValue(uint256 _value) piblik sèlmanOwner {
        uint256 oldValue = storedValue;
        storedValue = _value;
        emit ValueChanged(oldValue, _value);
    }

    function getValue() piblik view returns (uint256) {
        return storedValue;
    }
}
```

### Tip Done

```solidity
// Tip Valè
bool isActive = true;
uint256 amount = 100;          // Antye san siy (256 bits)
int256 temperature = -10;       // Antye ak siy
adrès bous = 0x123...;      // Adrès Eteryòm 20-byte
bayt32 hash = keccak256(...);  // Tablo byte gwosè fiks

// Tip Referans
string name = "Jeton";          // String dinamik
bayt done = hex"001234";       // Tablo byte dinamik
uint256[] numbers;              // Tablo dinamik
uint256[10] fixedArray;         // Tablo fiks

// Mapping
mapping(adrès => uint256) balances;
mapping(adrès => mapping(adrès => uint256)) allowances;

// Struct
struct Itilizatè {
    adrès bous;
    uint256 balance;
    bool isActive;
}

// Enum
enum Status { Pending, Active, Completed, Cancelled }
```

### Vizibilite Fonksyon ak Modifikatè

```solidity
contract VisibilityEgzanp {
    // Espesifikatè Vizibilite
    function piblikFunc() piblik { }      // Nenpòt moun ka rele
    function externalFunc() external { }  // Sèlman apèl ekstèn
    function internalFunc() internal { }  // Kontra sa a + derive
    function priveFunc() prive { }    // Sèlman kontra sa a

    // Mutabilite Eta
    function viewFunc() piblik view returns (uint256) {
        return storedValue;  // Li eta, pa gen modifikasyon
    }

    function pureFunc(uint256 a, uint256 b) piblik pure returns (uint256) {
        return a + b;  // Pa gen aksè eta ditou
    }

    function payableFunc() piblik payable {
        // Ka resevwa ETH
    }

    // Modifikatè Pèsonalize
    modifier costs(uint256 price) {
        require(msg.value >= price, "Insufficient payment");
        _;  // Kò fonksyon mete isit
    }

    function buy() piblik payable costs(1 ether) {
        // Bezwen 1 ETH pou rele
    }
}
```

### Modèl Komen

#### Jeton ERC-20 (Senplifye)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract SimpleToken {
    string piblik name;
    string piblik symbol;
    uint8 piblik decimals = 18;
    uint256 piblik totalSupply;

    mapping(adrès => uint256) piblik balanceOf;
    mapping(adrès => mapping(adrès => uint256)) piblik allowance;

    event Transfer(adrès indexed from, adrès indexed to, uint256 value);
    event Approval(adrès indexed owner, adrès indexed spender, uint256 value);

    constructor(string memory _name, string memory _symbol, uint256 _supply) {
        name = _name;
        symbol = _symbol;
        totalSupply = _supply * 10**decimals;
        balanceOf[msg.sender] = totalSupply;
    }

    function transfer(adrès to, uint256 amount) piblik returns (bool) {
        require(balanceOf[msg.sender] >= amount, "Insufficient balance");
        balanceOf[msg.sender] -= amount;
        balanceOf[to] += amount;
        emit Transfer(msg.sender, to, amount);
        return true;
    }

    function approve(adrès spender, uint256 amount) piblik returns (bool) {
        allowance[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function transferFrom(adrès from, adrès to, uint256 amount) piblik returns (bool) {
        require(balanceOf[from] >= amount, "Insufficient balance");
        require(allowance[from][msg.sender] >= amount, "Insufficient allowance");

        balanceOf[from] -= amount;
        balanceOf[to] += amount;
        allowance[from][msg.sender] -= amount;

        emit Transfer(from, to, amount);
        return true;
    }
}
```

---

## 7.4 Sekirite Kontra Entèlijan

Sekirite kritik—vilnerabilite ka mennen nan pèt lajan pèmanan.

### Vilnerabilite Komen

```
┌─────────────────────────────────────────────────────────────┐
│                 VILNERABILITE KONTRA ENTÈLIJAN               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. REENTRANCY                                              │
│     └── Atakan re-antre fonksyon anvan mizajou eta          │
│                                                              │
│  2. DEBÒDMAN/SOUFLAJ ANTYE                                  │
│     └── (Rezoud nan Solidity 0.8+)                          │
│                                                              │
│  3. KONTWÒL AKSÈ                                            │
│     └── Verifikasyon pèmisyon ki manke oswa enkòrèk         │
│                                                              │
│  4. FRONT-RUNNING                                           │
│     └── Atakan wè TX annatant epi aji premye                │
│                                                              │
│  5. MANIPILASYON ORACLE                                     │
│     └── Manipile flux pri oswa done ekstèn                  │
│                                                              │
│  6. DENI SÈVIS                                              │
│     └── Rann kontra pa ka itilize                           │
│                                                              │
│  7. ERÈ LOJIK                                               │
│     └── Enplemantasyon lojik biznis enkòrèk                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Egzanp Atak Reentrancy

```solidity
// KONTRA VILNERAB
contract VulnerableBank {
    mapping(adrès => uint256) piblik balances;

    function withdraw() piblik {
        uint256 amount = balances[msg.sender];
        // VILNERABILITE: Apèl ekstèn anvan mizajou eta
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success);
        balances[msg.sender] = 0;  // Twò ta!
    }
}

// KONTRA ATAKAN
contract Ataker {
    VulnerableBank piblik bank;

    constructor(adrès _bank) {
        bank = VulnerableBank(_bank);
    }

    function atak() piblik payable {
        bank.deposit{value: 1 ether}();
        bank.withdraw();
    }

    receive() external payable {
        if (adrès(bank).balance >= 1 ether) {
            bank.withdraw();  // Re-antre anvan balans mete a 0
        }
    }
}
```

### Enplemantasyon Sekirize

```solidity
// KONTRA SEKIRIZE - Modèl Checks-Effects-Interactions
contract SecureBank {
    mapping(adrès => uint256) piblik balances;

    function withdraw() piblik {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "Non balance");

        // CHECKS: Valide kondisyon
        // EFFECTS: Mizajou eta ANVAN apèl ekstèn
        balances[msg.sender] = 0;

        // INTERACTIONS: Apèl ekstèn dènye
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");
    }
}

// Altènativ: Itilize ReentrancyGuard
import "@openzeppelin/contracts/sekirite/ReentrancyGuard.sol";

contract SecureBankWithGuard se ReentrancyGuard {
    mapping(adrès => uint256) piblik balances;

    function withdraw() piblik nonReentrant {
        uint256 amount = balances[msg.sender];
        balances[msg.sender] = 0;
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success);
    }
}
```

### Meyè Pratik Sekirite

```
┌─────────────────────────────────────────────────────────────┐
│               MEYÈ PRATIK SEKIRITE                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  KALITE KÒD:                                                │
│  ├── Itilize dènye vèsyon Solidity (0.8+)                   │
│  ├── Swiv modèl Checks-Effects-Interactions                 │
│  ├── Itilize kontra OpenZeppelin ki teste nan batay         │
│  ├── Enplemante kontwòl aksè apwopriye                      │
│  └── Evite assembly sof si nesesè                           │
│                                                              │
│  TÈS:                                                       │
│  ├── Tès inite ak gwo kouvèti                               │
│  ├── Tès entegrasyon                                        │
│  ├── Tès fuzz                                               │
│  ├── Verifikasyon fòmèl (pou kontra kritik)                 │
│  └── Deployman testnet anvan mainnet                        │
│                                                              │
│  ODIT:                                                      │
│  ├── Revizyon sekirite entèn                                │
│  ├── Odit tyès pati pwofesyonèl                             │
│  ├── Pwogram bounti bòg                                     │
│  └── Siveyans kontini                                       │
│                                                              │
│  OPERASYON:                                                 │
│  ├── Enplemante mekanis pòz                                 │
│  ├── Itilize timelock pou fonksyon admin                    │
│  ├── Multi-sig pou operasyon pwopriyetè                     │
│  └── Deployman gradyèl ak limit                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7.5 Tès ak Deployman

### Frèmwòk Devlopman

```
Frèmwòk Kontra Entèlijan Popilè:

┌────────────────┬─────────────────────────────────────────────┐
│ Frèmwòk        │ Karakteristik                               │
├────────────────┼─────────────────────────────────────────────┤
│ Hardhat        │ Pi popilè, JavaScript/TypeScript,           │
│                │ ekselan debogaj, ekosistèm plugin           │
├────────────────┼─────────────────────────────────────────────┤
│ Foundry        │ Baze sou Rust, rapid, tès Solidity,        │
│                │ fuzzing entegre                             │
├────────────────┼─────────────────────────────────────────────┤
│ Truffle        │ Frèmwòk orijinal, ekosistèm mati            │
├────────────────┼─────────────────────────────────────────────┤
│ Brownie        │ Baze sou Python, bon pou syans done         │
└────────────────┴─────────────────────────────────────────────┘
```

### Egzanp Tès (Hardhat)

```javascript
// test/SimpleDepo.test.js
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("SimpleDepo", function () {
    let depo;
    let owner;
    let addr1;

    beforeEach(asenkronize function () {
        [owner, addr1] = await ethers.getSigners();
        const SimpleDepo = await ethers.getContractFactory("SimpleDepo");
        depo = await SimpleDepo.deploy();
    });

    describe("Deployment", function () {
        it("Should set right owner", asenkronize function () {
            expect(await depo.owner()).to.equal(owner.adrès);
        });

        it("Should start ak value 0", asenkronize function () {
            expect(await depo.getValue()).to.equal(0);
        });
    });

    describe("setValue", function () {
        it("Should update value lè called by owner", asenkronize function () {
            await depo.setValue(42);
            expect(await depo.getValue()).to.equal(42);
        });

        it("Should emit ValueChanged event", asenkronize function () {
            await expect(depo.setValue(42))
                .to.emit(depo, "ValueChanged")
                .withArgs(0, 42);
        });

        it("Should revert lè called by non-owner", asenkronize function () {
            await expect(
                depo.connect(addr1).setValue(42)
            ).to.be.revertedWith("Not owner");
        });
    });
});
```

### Skrip Deployman

```javascript
// scripts/deploy.js
const { ethers } = require("hardhat");

asenkronize function main() {
    // Jwenn deployè
    const [deployer] = await ethers.getSigners();
    console.log("Deploying ak account:", deployer.adrès);
    console.log("Account balance:", (await deployer.getBalance()).toString());

    // Deplwaye kontra
    const SimpleDepo = await ethers.getContractFactory("SimpleDepo");
    const depo = await SimpleDepo.deploy();
    await depo.deployed();

    console.log("SimpleDepo deployed to:", depo.adrès);

    // Verifye sou Etherscan (opsyonèl)
    if (rezo.name !== "hardhat") {
        console.log("Waiting pou blòk konfimasyon...");
        await depo.deployTranzaksyon.wait(6);

        await hre.run("verify:verify", {
            adrès: depo.adrès,
            constructorArguments: [],
        });
    }
}

main()
    .then(() => pwosesis.exit(0))
    .catch((error) => {
        console.error(error);
        pwosesis.exit(1);
    });
```

### Lis Verifikasyon Deployman

```
┌─────────────────────────────────────────────────────────────┐
│                 LIS VERIFIKASYON DEPLOYMAN                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ANVAN DEPLOYMAN:                                           │
│  □ Tout tès pase                                            │
│  □ Odit kòd fini                                            │
│  □ Optimizasyon gaz fèt                                     │
│  □ Paramèt konstriktè verifye                               │
│  □ Bous deployman finanse                                   │
│  □ Pri gaz rezo akseptab                                    │
│                                                              │
│  DEPLOYMAN TESTNET:                                         │
│  □ Deplwaye sou testnet (Goerli, Sepolia)                  │
│  □ Teste tout fonksyon                                      │
│  □ Verifye kontra sou eksploratè blòk                       │
│  □ Teste ak senaryo reyalis                                 │
│                                                              │
│  DEPLOYMAN MAINNET:                                         │
│  □ Double-tcheke tout paramèt                               │
│  □ Deplwaye pandan peryòd gaz ba                            │
│  □ Verifye kontra imedyatman                                │
│  □ Teste fonksyon kritik                                    │
│  □ Anonse bay kominote                                      │
│                                                              │
│  APRE DEPLOYMAN:                                            │
│  □ Konfigire siveyans                                       │
│  □ Dokimante adrès kontra                                   │
│  □ Transfere pwopriyete si nesesè                           │
│  □ Kòmanse pwogram bounti bòg                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7.6 Rezime Chapit

### Pwen Kle

1. **Kontra entèlijan se pwogram ki egzekite tèt yo** ki otomatize ranfòsman akò san entèmedyè.

2. **Plizyè platfòm egziste** pou kontra entèlijan, ak Eteryòm/EVM ki pi etabli nan ekosistèm nan.

3. **Solidity se lang dominan**, ak modèl espesifik pou jesyon eta, kontwòl aksè, ak entèraksyon.

4. **Sekirite primòdyal**—vilnerabilite tankou reentrancy ka mennen nan pèt lajan katastwofik.

5. **Tès ak odit apwofondi** esansyèl anvan deplwaye kontra ki pral jere vre valè.

### Tèm Kle

- **Kontra Entèlijan**: Pwogram blokchen ki egzekite tèt li
- **EVM**: Machin Vityèl Eteryòm
- **Solidity**: Lang pwogramasyon Eteryòm prensipal
- **ABI**: Interface Binè Aplikasyon
- **Reentrancy**: Vilnerabilite nan apèl rekursif
- **Gaz**: Inite kou konpitasyonèl
- **Modifikatè**: Kondisyon fonksyon reitilizab
- **Evènman**: Log emèt pou endeksasyon andeyò chèn

### Kesyon Revizyon

1. Ki sa ki fè kontra entèlijan diferan de kontra tradisyonèl?
2. Eksplike modèl Checks-Effects-Interactions.
3. Ki sa ki yon atak reentrancy e kijan ou evite li?
4. Poukisa evènman enpòtan nan devlopman kontra entèlijan?
5. Ki sa ki ta dwe nan lis verifikasyon anvan deployman?

### Egzèsis Pratik

1. Ekri yon kontra vòt senp ak kontwòl aksè
2. Enplemante yon jeton ERC-20 ak fonksyon minting
3. Kreye yon swit tès ak 100% kouvèti kòd
4. Deplwaye yon kontra sou yon testnet epi verifye li

### Lekti Adisyonèl

- Dokimantasyon Solidity: docs.soliditylang.org
- OpenZeppelin Contracts: docs.openzeppelin.com
- Meyè Pratik Kontra Entèlijan Eteryòm
- "Mastering Eteryòm" pa Antonopoulos ak Wood

---

*Chapit Anvan: [Chapit 6: Tranzaksyon ak Skrip](chapit06-tranzaksyon.md)*

*Pwochen Chapit: [Chapit 8: Achitekti Rezo](chapit08-achitekti-rezo.md)*
