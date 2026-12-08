# 💻 Solidity — Do código à Blockchain

## 📑 Sumário

- [1. Fluxo de desenvolvimento](#1-fluxo-de-desenvolvimento)
- [2. Smart contract](#2-smart-contract)
- [3. Anatomia e tipos](#3-anatomia-e-tipos)
- [4. Constructor e msg.sender](#4-constructor-e-msgsender)
- [5. Call e Transaction](#5-call-e-transaction)
- [6. Compilação](#6-compilação)
- [7. Deploy](#7-deploy)
- [8. Contrato completo](#8-contrato-completo)
- [9. Prática e revisão](#9-prática-e-revisão)

## 1. Fluxo de desenvolvimento

```mermaid
flowchart LR
 A[Hardhat configurado] --> B[Arquivo .sol] --> C[Compilação] --> D[Deploy] --> E[Interação]
```

**Solidity** é a linguagem utilizada para escrever os contratos da aula. **Hardhat** é o ambiente de desenvolvimento utilizado para compilar, implantar e testar contratos em uma blockchain local.

<details>
<summary>❓ Escrever o arquivo .sol já cria um contrato na blockchain?</summary>

Não. É necessário compilar e realizar o deploy.
</details>

## 2. Smart contract

| Elemento | Significado |
|---|---|
| Código | Regras executadas pela rede |
| Estado | Dados persistentes, consultáveis e alteráveis conforme as regras |
| Endereço | Identificação da instância implantada na blockchain |

<details>
<summary>❓ O que é o estado do contrato?</summary>

O conjunto de dados persistentes armazenados pelo contrato.
</details>

## 3. Anatomia e tipos

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;
contract Certificado {
    string public aluno;
    string public curso;
    address public emissor;
}
```

- `pragma`: faixa de versões compatíveis do compilador. `^0.8.28` aceita versões a partir de 0.8.28 e anteriores a 0.9.0.
- `contract`: declaração do contrato.
- `public`: visibilidade; em variáveis de estado, gera um getter automaticamente.
- Variáveis de estado: dados persistentes.
- `SPDX-License-Identifier`: identificação da licença.

| Tipo | Significado | Exemplo |
|---|---|---|
| `string` | Texto | Nome, curso |
| `uint` | Inteiro sem sinal (uint256 por padrão) | Carga horária: 60 |
| `bool` | Verdadeiro ou falso | true |
| `address` | Endereço de conta ou contrato | 0x... |

<details>
<summary>❓ Quais tipos usar para nome, carga horária, validade e emissor?</summary>

`string`, `uint`, `bool` e `address`, respectivamente.
</details>

## 4. Constructor e msg.sender

```solidity
constructor(string memory _aluno, string memory _curso) {
    aluno = _aluno;
    curso = _curso;
    emissor = msg.sender;
}
```

- `constructor`: executado uma única vez por instância, durante o deploy.
- `msg.sender`: endereço de quem fez a chamada imediata; no construtor, quem criou o contrato.
- `memory`: localização temporária dos dados durante a execução.

> ⚠️ `msg.sender` não é necessariamente o proprietário do contrato. Depende de quem realiza a chamada.

<details>
<summary>❓ Se outra conta chamar uma função, msg.sender continua sendo o emissor?</summary>

Não. Representa o chamador imediato daquela execução.
</details>

## 5. Call e Transaction

```solidity
function dados() public view returns (string memory, string memory) {
    return (aluno, curso);
}
function alterarCurso(string memory _curso) public {
    curso = _curso;
}
```

| Característica | Call (consulta local) | Transaction |
|---|---|---|
| Estado persistente | Não altera | Pode alterar |
| Inclusão em bloco | Não | Sim |
| Taxa de gas | Não cobrada na consulta local | Normalmente cobrada |
| Exemplo | `dados()` | `alterarCurso("Blockchain")` |

`view` permite ler, mas não modificar o estado. Uma transação pode falhar ou não produzir uma alteração. Uma função `view` chamada durante uma transação também pode consumir gas dessa transação.

<details>
<summary>❓ Consultar dados exige uma nova transação?</summary>

Não, uma consulta local pode ser executada sem inclusão em bloco e sem alterar o estado.
</details>

## 6. Compilação

```mermaid
flowchart TD
 A[Certificado.sol] --> B[Compilador Solidity]
 B --> C[Bytecode]
 B --> D[ABI]
 C --> E[Artifact Hardhat]
 D --> E
```

| Termo | Função |
|---|---|
| Bytecode | Código executável pela EVM (Ethereum Virtual Machine) |
| ABI | Application Binary Interface: descreve como chamar funções e interpretar retornos |
| Artifact | Arquivo gerado pelo Hardhat com informações como bytecode e ABI |

💡 Analogia: bytecode é o código que a máquina executa; ABI é o manual de comunicação com o contrato.

<details>
<summary>❓ ABI e bytecode são a mesma coisa?</summary>

Não. ABI descreve a interface; bytecode contém instruções executáveis.
</details>

## 7. Deploy

```mermaid
flowchart LR
 A[Conta / signer] --> B[Transação de deploy] --> C[Blockchain local] --> D[Endereço do contrato]
```

Deploy registra uma nova instância do contrato na blockchain. O construtor inicializa seu estado. Um signer representa a conta que autoriza a transação no exemplo da aula.

<details>
<summary>❓ Qual a diferença entre compilar e fazer deploy?</summary>

Compilar gera os artefatos do código; deploy implanta uma instância na rede e estabelece seu endereço.
</details>

## 8. Contrato completo

Exemplo reunindo os trechos dos slides:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract Certificado {
    string public aluno;
    string public curso;
    address public emissor;

    constructor(string memory _aluno, string memory _curso) {
        aluno = _aluno;
        curso = _curso;
        emissor = msg.sender;
    }

    function dados() public view returns (string memory, string memory) {
        return (aluno, curso);
    }

    function alterarCurso(string memory _curso) public {
        curso = _curso;
    }
}
```

> ⚠️ Complemento de segurança: esse exemplo didático permite que qualquer conta chame `alterarCurso`. Para restringir a alteração ao emissor, seria necessário adicionar controle de acesso, por exemplo `require(msg.sender == emissor, "Sem permissao");` antes da atribuição. O código acima reproduz a lógica da aula, sem essa alteração. Não foi compilado ou executado neste resumo.

### 🧠 Pergunta-guia

<details>
<summary>O que acontece entre escrever uma função Solidity e a informação aparecer na blockchain?</summary>

Código → compilação → bytecode/ABI → deploy → endereço → chamada/transação → novo estado (se a transação for bem-sucedida e modificar o estado).
</details>

<details>
<summary>Uma variável public pode ser alterada diretamente por qualquer usuário?</summary>

Não. O getter automático permite consultar. Para alterar o valor, deve existir uma operação autorizada pelo código do contrato.
</details>

<details>
<summary>O constructor executa toda vez que uma função é chamada?</summary>

Não, apenas na criação daquela instância.
</details>

