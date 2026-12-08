# 💻 Slide 4 — Solidity: Do código à Blockchain

## 1. Fluxo de desenvolvimento

**Solidity:** linguagem para programar smart contracts.
**Hardhat:** ambiente para compilar, testar e implantar contratos.

```mermaid
flowchart LR
 A[Contrato .sol] --> B[Compilação] --> C[Deploy] --> D[Endereço] --> E[Interação]
```

## 2. 📜 Smart Contract

| Elemento | Função |
|---|---|
| Código | Regras executadas pela rede |
| Estado | Dados persistentes |
| Endereço | Identifica a instância implantada |

## 3. 🧩 Estrutura e tipos

| Termo | Significado |
|---|---|
| `pragma` | Versões compatíveis do compilador |
| `contract` | Declara o contrato |
| `public` | Visibilidade; gera getter em variáveis de estado |
| `memory` | Dados temporários |
| `string` | Texto |
| `uint` | Inteiro não negativo |
| `bool` | Verdadeiro ou falso |
| `address` | Endereço de conta ou contrato |

## 4. 👤 Constructor e msg.sender

- `constructor`: executa uma vez por instância, no deploy.
- `msg.sender`: endereço do chamador imediato, não necessariamente o proprietário.

## 5. 📖 Call × Transaction

| Call (consulta local) | Transaction |
|---|---|
| Não altera estado persistente | Pode alterar estado |
| Não entra em bloco | Entra em bloco |
| Não cobra gas | Normalmente cobra gas |

`view`: lê o estado sem modificá-lo.

## 6. ⚙️ Compilação

| Conceito | Função |
|---|---|
| Bytecode | Código executável pela EVM |
| ABI | Interface de comunicação com o contrato |
| EVM | Máquina virtual que executa o bytecode |
| Artifact | Arquivo com ABI, bytecode e outras informações |

## 7. 🚀 Deploy

Transação que implanta uma instância do contrato, executa o constructor, inicializa o estado e estabelece seu endereço.

> [!IMPORTANT]
> Compilar gera artefatos; deploy implanta o contrato.

## 8. 💻 Exemplo de código

```solidity
pragma solidity ^0.8.28;
contract Certificado {
    string public curso;
    address public emissor;

    constructor(string memory _curso) {
        curso = _curso;
        emissor = msg.sender;
    }

    function dados() public view returns (string memory) {
        return curso;
    }

    function alterarCurso(string memory _curso) public {
        curso = _curso;
    }
}
```

`dados()` consulta; `alterarCurso()` modifica. Exemplo reduzido da aula, sem controle de acesso e não executado.

## 9. 🎯 Revisão rápida

<details>
<summary>O arquivo .sol já existe na blockchain?</summary>

Não. Precisa ser compilado e implantado.
</details>

<details>
<summary>Quando o constructor executa?</summary>

Uma única vez por instância, no deploy.
</details>

<details>
<summary>ABI e bytecode são iguais?</summary>

Não. ABI descreve a interface; bytecode é executável.
</details>

<details>
<summary>Uma variável public pode ser alterada diretamente?</summary>

Não. O getter permite consultar; alterações dependem das operações do contrato.
</details>
