# 🧰 Slide 7 — Solidity: Hardhat 3

## 1. 🛠️ Principais ferramentas

| Ferramenta | Função |
|---|---|
| NVM | Gerenciar versões do Node.js. |
| Node.js | Ambiente de execução JavaScript. |
| npm | Gerenciar pacotes e dependências. |
| npx | Executar comandos de pacotes. |
| Solidity | Programar contratos inteligentes. |
| Hardhat 3 | Compilar, testar e implantar contratos. |
| Viem | Interagir com Ethereum e seus contratos. |
| Ignition | Coordenar o deploy. |
| EVM | Executar o bytecode. |
| TypeScript | JavaScript com tipagem. |

⭐ Hardhat é o ambiente de desenvolvimento, Ignition coordena a implantação e Viem permite a interação.

## 2. 💻 Principais comandos

| Comando | Finalidade |
|---|---|
| `nvm install 22.20.0` | Instalar Node.js. |
| `nvm use 22.20.0` | Selecionar a versão. |
| `npm init -y` | Criar o `package.json`. |
| `npm install --save-dev hardhat` | Instalar Hardhat. |
| `npx hardhat --init` | Inicializar o projeto. |
| `npx hardhat build` | Compilar contratos. |
| `npx hardhat node` | Iniciar a blockchain local. |
| `npx hardhat ignition deploy ...` | Implantar o contrato. |

Versão do Node utilizada na aula: 22.20.0. Template: TypeScript, Node Test Runner e Viem. A instalação sem versão explícita não fixa Hardhat 3.

## 3. 📂 Estrutura do projeto

| Pasta ou arquivo | Finalidade |
|---|---|
| `contracts/` | Contratos Solidity. |
| `ignition/modules/` | Módulos de deploy. |
| `test/` | Testes. |
| `artifacts/` | Artefatos da compilação. |
| `node_modules/` | Dependências instaladas. |
| `hardhat.config.ts` | Configurações do Hardhat. |
| `package.json` | Dependências e scripts. |

## 4. 🌐 Tipos de rede

| Rede | Finalidade |
|---|---|
| Rede local (Hardhat Node) | Desenvolvimento com ETH fictício. |
| Testnet (Sepolia) | Rede pública de testes. |
| Mainnet | Rede de produção com ativos reais. |

⚠️ Nunca utilize as chaves privadas padrão do Hardhat para armazenar fundos reais.

## 5. 🚀 Fluxo de desenvolvimento

```mermaid
flowchart TD
    A[Escrever - Solidity] --> B[Compilar - Hardhat]
    B --> C[Iniciar rede - Hardhat Node]
    C --> D[Deploy - Ignition]
    D --> E[Endereço do contrato]
    E --> F[Interagir - Viem]
```

**Dois terminais:** um mantém a rede local ativa e o outro executa os comandos do projeto.

```bash
# Terminal 1
npx hardhat node
# Terminal 2
npx hardhat build
npx hardhat ignition deploy ignition/modules/Counter.ts --network localhost
```

**Compilação:** gera bytecode (executado pela EVM) e ABI (interface de comunicação). **Deploy:** implanta uma instância com endereço próprio.

## 6. 🎯 Revisão rápida

<details><summary>Qual a diferença entre npm, npx e NVM?</summary>

npm gerencia pacotes; npx executa comandos de pacotes; NVM gerencia versões do Node.js.
</details>

<details><summary>Qual comando compila e qual inicia a rede local?</summary>

`npx hardhat build` compila; `npx hardhat node` inicia a rede.
</details>

<details><summary>Qual ferramenta coordena o deploy e qual interage com o contrato?</summary>

Ignition e Viem, respectivamente.
</details>

<details><summary>Compilar já cria um contrato na blockchain?</summary>

Não. É necessário fazer deploy.
</details>

<details><summary>Por que utilizar dois terminais?</summary>

Para manter a rede local ativa enquanto executamos os comandos do projeto.
</details>
