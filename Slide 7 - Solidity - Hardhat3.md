# 🧰 Solidity — Hardhat 3 e preparação do ambiente

## 📑 Sumário

- [Ferramentas](#1-ferramentas)
- [Preparação do ambiente](#2-preparação-do-ambiente)
- [Template e dependências](#3-template-e-dependências)
- [Estrutura do projeto](#4-estrutura-do-projeto)
- [Compilação](#5-compilação)
- [Blockchain local](#6-blockchain-local)
- [Deploy com Ignition](#7-deploy-com-ignition)
- [Dois terminais](#8-dois-terminais)
- [Fluxo completo](#9-fluxo-completo)
- [Revisão final](#10-revisão-final)

## 1. Ferramentas

| Ferramenta | Responsabilidade |
|---|---|
| NVM | Instalar e alternar versões do Node.js |
| Node.js | Ambiente de execução JavaScript e suporte à execução TypeScript |
| npm | Gerenciar dependências |
| Solidity | Escrever contratos inteligentes |
| VS Code | Editar código; extensão Solidity auxilia autocomplete e diagnóstico |
| Hardhat 3 | Compilar, testar, depurar, executar rede local e fazer deploy |
| Viem | Ler dados, enviar transações e interagir com Ethereum |
| TypeScript | JavaScript com tipagem, usado em configuração, testes e módulos |
| Ignition | Coordenar deploy declarativo |
| EVM | Executar bytecode |

<details><summary>❓ Qual a diferença entre Hardhat e Viem?</summary>

Hardhat é o ambiente de desenvolvimento; Viem é uma biblioteca de interação com Ethereum.
</details>

## 2. Preparação do ambiente

Versão utilizada pela professora (não uma indicação da versão mais recente):

```bash
nvm list
nvm install 22.20.0
nvm use 22.20.0
node -v
npm -v
```

`nvm list` lista versões; `nvm install` instala; `nvm use` seleciona. Os dois últimos comandos verificam as versões de Node e npm. Pressupõe-se NVM instalado.

```bash
mkdir teste
cd teste
npm init -y
npm install --save-dev hardhat
npx hardhat --init
```

| Comando | Finalidade |
|---|---|
| `mkdir` / `cd` | Criar / acessar pasta |
| `npm init -y` | Criar package.json com padrões |
| `--save-dev` | Registrar dependência de desenvolvimento |
| `npx` | Executar comandos de pacotes, preferindo o pacote local quando disponível |
| `hardhat --init` | Inicializar projeto |

> [!NOTE]
> Os comandos reproduzem os slides. A instalação sem versão explícita não fixa a versão 3; para reproduzir especificamente a série 3, pode-se usar `npm install --save-dev hardhat@3` (complemento).

<details><summary>❓ npm, npx e NVM são iguais?</summary>

Não. npm gerencia pacotes, npx executa comandos de pacotes e NVM gerencia versões do Node.js.
</details>

## 3. Template e dependências

Template da aula: **A TypeScript Hardhat project using Node Test Runner and Viem**.

- Node Test Runner: mecanismo nativo de testes do Node.
- ESM: padrão de módulos JavaScript; o projeto usa `"type": "module"` no package.json.

| Pacote | Função |
|---|---|
| hardhat | Núcleo do ambiente |
| @nomicfoundation/hardhat-toolbox-viem | Plugins e integrações |
| @nomicfoundation/hardhat-ignition | Deploy declarativo |
| viem | Comunicação Ethereum |
| typescript + @types/node | Tipagem e suporte Node |
| forge-std | Utilidades para testes Solidity compatíveis com Foundry |

<details><summary>❓ Para que serve package.json?</summary>

Registra informações do projeto, dependências e scripts, além da configuração de módulos.
</details>

## 4. Estrutura do projeto

```text
teste/
├── contracts/          # Contratos .sol
├── ignition/modules/   # Módulos de deploy
├── test/               # Testes TypeScript
├── hardhat.config.ts   # Configuração
├── package.json        # Dependências e scripts
├── node_modules/       # Pacotes instalados
└── artifacts/          # Artefatos após compilação (complemento)
```

Não edite manualmente `node_modules/`.

<details><summary>❓ Onde ficam os contratos e módulos de deploy?</summary>

Em `contracts/` e `ignition/modules/`, respectivamente.
</details>

## 5. Compilação

```bash
npx hardhat build
```

```mermaid
flowchart TD
    A[Contrato .sol] --> B[Compilador Solidity]
    B --> C[Bytecode]
    B --> D[ABI]
    C --> E[Artifact]
    D --> E
```

| Conceito | Significado |
|---|---|
| Bytecode | Código executável pela EVM |
| ABI | Interface que descreve como chamar funções e interpretar retornos |
| Artifact | Arquivo gerado com informações da compilação |

> [!IMPORTANT]
> Bytecode e ABI são produtos da compilação; a ABI não é produzida a partir do bytecode como uma etapa obrigatoriamente posterior. Compilar não implanta o contrato.

<details><summary>❓ O que a EVM executa?</summary>

Bytecode, não o código-fonte Solidity nem a ABI.
</details>

## 6. Blockchain local

```bash
npx hardhat node
```

Cria uma rede Ethereum simulada no computador, com contas de teste e ETH fictício. Exibe endereços e chaves privadas de teste conhecidas e descartáveis.

| Rede local | Testnet pública (ex.: Sepolia) | Mainnet (complemento) |
|---|---|---|
| Simulada no computador | Rede pública de testes | Rede de produção |
| ETH fictício local | ETH de teste | ETH com valor econômico |
| Ambiente de desenvolvimento | Testes em rede compartilhada | Uso real |

> [!WARNING]
> Nunca envie fundos reais aos endereços de teste do Hardhat nem reutilize suas chaves privadas em produção. Ao reiniciar uma rede local padrão, seu estado geralmente é reiniciado (complemento).

<details><summary>❓ Hardhat Node é uma testnet pública?</summary>

Não. É uma rede local simulada. Sepolia é um exemplo de testnet pública.
</details>

## 7. Deploy com Ignition

O módulo declara o que será implantado; Ignition coordena o deploy.

Arquivo `ignition/modules/Counter.ts` (exemplo dos slides):

```typescript
import { buildModule } from "@nomicfoundation/hardhat-ignition/modules";

export default buildModule("CounterModule", (m) => {
    const counter = m.contract("Counter");
    return { counter };
});
```

```bash
npx hardhat ignition deploy ignition/modules/Counter.ts --network localhost
```

Pressupõe o contrato `Counter` presente, template configurado e rede local ativa. `--network localhost` seleciona a rede local configurada. O deploy cria uma instância com endereço próprio (`0x...`).

<details><summary>❓ Compilar e fazer deploy são a mesma coisa?</summary>

Não. Compilar gera artefatos; deploy registra uma instância do contrato na blockchain por meio de uma transação.
</details>

## 8. Dois terminais

**Terminal 1 — blockchain:**

```bash
npx hardhat node
```

Mantenha aberto.

**Terminal 2 — desenvolvedor:**

```bash
npx hardhat build
npx hardhat ignition deploy ignition/modules/Counter.ts --network localhost
```

Use para compilar, testar e implantar. O comando de deploy está em uma única linha para facilitar o uso também no Windows.

<details><summary>❓ Por que dois terminais?</summary>

Para manter a rede local ativa enquanto executamos comandos que interagem com ela.
</details>

## 9. Fluxo completo

```mermaid
flowchart TD
    A[Escrever Solidity] --> B[Compilar com Hardhat]
    B --> C[Iniciar Hardhat Node]
    C --> D[Deploy com Ignition]
    D --> E[Endereço do contrato]
    E --> F[Interagir com Viem]
```

**Leitura:** consulta dados sem alteração persistente. **Escrita:** envia transação que pode alterar o estado (conexão com a aula seguinte).

## 10. Revisão final

<details><summary>❓ Qual comando compila o projeto nesta aula?</summary>

`npx hardhat build`.
</details>
<details><summary>❓ Qual comando cria a rede local?</summary>

`npx hardhat node`.
</details>
<details><summary>❓ Qual ferramenta coordena o deploy?</summary>

Hardhat Ignition.
</details>
<details><summary>❓ Qual biblioteca permite interagir com Ethereum?</summary>

Viem.
</details>
<details><summary>❓ O que acontece ao fazer deploy?</summary>

Uma nova instância do contrato é criada na blockchain e recebe um endereço.
</details>
<details><summary>❓ Posso usar chaves de teste com fundos reais?</summary>

Não. As chaves padrão de teste são conhecidas e inseguras para uso real.
</details>
