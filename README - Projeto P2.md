# ⛓️ Estudos de Blockchain — DiplomaChain

Material de revisão prática da disciplina **Elaborar Plano de Implementação de um Blockchain**. O projeto DiplomaChain foi desenvolvido em duas fases: criação e testes de um contrato inteligente e integração com uma interface web.

## 🧭 Navegação rápida

[O problema e a solução](#secao-1) · [Conceitos fundamentais](#secao-2) · [Fase 1 — Contrato inteligente](#secao-3) · [Fase 2 — Interface web](#secao-4) · [Configuração e execução](#secao-5) · [Integração JavaScript](#secao-6) · [Testes realizados](#secao-7) · [Problemas e soluções](#secao-8) · [Revisão rápida](#secao-9)

<a id="secao-1"></a>

## 🎯 1. O problema e a solução

O projeto busca facilitar a verificação de diplomas e identificar documentos que não correspondem ao original registrado por uma instituição autorizada.

A instituição registra o **hash SHA-256** do arquivo. Quando uma empresa recebe o PDF, o sistema calcula novamente seu hash e consulta a blockchain. Se os dados do arquivo forem alterados, o hash será diferente, salvo uma colisão criptográfica extremamente improvável.

Na blockchain ficam o hash, o endereço da instituição emissora, a data do registro e o status. O PDF e os dados pessoais não são enviados à rede. A solução complementa, mas não substitui, a validação legal de diplomas.

<a id="secao-2"></a>

## 📚 2. Conceitos fundamentais

| Conceito | O que significa |
|---|---|
| Blockchain | Registro distribuído de operações, protegido por criptografia e mecanismos de consenso. |
| Smart Contract | Programa implantado na blockchain que executa regras de negócio. |
| Solidity | Linguagem usada para escrever o contrato inteligente. |
| EVM | Máquina virtual que executa o código compilado dos contratos Ethereum. |
| Hash SHA-256 | Impressão digital do conteúdo de um arquivo, com 256 bits (64 caracteres hexadecimais). Não é criptografia reversível. |
| Carteira | Gerencia chaves e permite assinar transações. O endereço identifica a conta. |
| Gas | Unidade que mede o trabalho computacional de uma operação. |
| Deploy | Implantação do contrato em uma rede blockchain. |
| ABI | Descrição das funções, parâmetros, retornos e eventos do contrato, usada pelo JavaScript. |
| RPC | Interface de comunicação entre aplicações e um nó da blockchain. |

Um banco de dados tradicional também poderia implementar a solução. A diferença está no modelo de confiança, na distribuição dos registros e na rastreabilidade. Neste projeto, o Hardhat simula uma rede local, não uma rede pública descentralizada.

<a id="secao-3"></a>

## 🧩 3. Fase 1 — Contrato inteligente e Remix IDE

O arquivo `VerificacaoDiplomas.sol` contém as regras do sistema.

### Estrutura do Solidity

```solidity
struct Diploma {
    address instituicaoEmissora;
    uint256 dataEmissao;
    bool revogado;
    bool existe;
}
mapping(bytes32 => Diploma) public diplomas;
```

- `struct`: agrupa informações de um diploma.
- `mapping`: associa uma chave (hash) aos dados do registro. Outro mapping associa endereços às autorizações das instituições.
- `address`: representa um endereço Ethereum; `bool`: verdadeiro ou falso; `uint256`: inteiro sem sinal; `bytes32`: valor de 32 bytes.
- `constructor`: executado no deploy; define o administrador como `msg.sender` (conta responsável pela operação).
- `modifier` e `require`: aplicam restrições. Se uma condição falhar, a operação é revertida (`revert`).
- `block.timestamp`: data e hora do bloco, usada como data do registro, não necessariamente da emissão acadêmica.
- `event` e `emit`: definem e registram eventos para rastrear operações.
- `view`: indica uma função que não modifica o estado do contrato.

### Funções e permissões

| Função | Finalidade | Quem pode executar |
|---|---|---|
| `administrador()` | Consultar administrador | Qualquer conta |
| `cadastrarInstituicao(address)` | Autorizar uma instituição | Administrador |
| `instituicoesAutorizadas(address)` | Consultar autorização | Qualquer conta |
| `registrarDiploma(bytes32)` | Registrar um hash único e não nulo | Instituição autorizada |
| `consultarDiploma(bytes32)` | Consultar existência, status, emissor e data | Qualquer conta |
| `revogarDiploma(bytes32)` | Invalidar um registro existente e ativo | Administrador ou instituição emissora |

O administrador não registra diplomas automaticamente: também precisa estar autorizado como instituição.

### Como testamos no Remix

1. Importamos o `.sol` no [Remix IDE](https://remix.ethereum.org/).
2. Compilamos o código (`Compile`) com versão compatível com `^0.8.20`.
3. Selecionamos Remix VM e fizemos o `Deploy` com a primeira conta.
4. Cadastramos a segunda conta como instituição e registramos um hash fictício.
5. Consultamos com a terceira conta, testamos um hash desconhecido e uma tentativa de revogação sem permissão.
6. Revogamos com a instituição emissora e consultamos novamente.

**Call** é uma leitura (sem pagamento de gas na consulta externa). **Transact** envia uma transação que pode alterar o estado e consome gas. Compilar não é o mesmo que implantar.

<a id="secao-4"></a>

## 🌐 4. Fase 2 — Interface web e blockchain local

A segunda fase reaproveitou o contrato da primeira, sem alterar suas regras. Criamos uma DApp (aplicação que interage com contratos na blockchain) usando HTML, CSS e JavaScript.

```mermaid
flowchart TD
    A[Interface web] <--> B[Ethers.js]
    B <--> C[MetaMask]
    C <--> D[Hardhat - rede local]
    D <--> E[Smart Contract Solidity]
```

| Ferramenta | Papel no projeto |
|---|---|
| VS Code | Editor de código e terminal |
| Node.js e npm | Ambiente JavaScript e gerenciamento de dependências |
| Hardhat 3 | Compilação, rede local de testes e deploy |
| Ethers.js 6 | Integração do JavaScript com a carteira e o contrato |
| MetaMask | Seleção das contas e confirmação das transações |
| Web Crypto API | Geração de SHA-256 no navegador |
| http-server | Servidor HTTP para executar a interface |

<a id="secao-5"></a>

## ⚙️ 5. Configuração e execução na prática

### Preparação inicial (Windows)

Instalamos Node.js e verificamos `node -v` e `npm -v`. No terminal CMD, dentro da pasta do projeto, executamos:

```bash
npm init -y
npm install --save-dev hardhat@3
npm install --save-dev @nomicfoundation/hardhat-ethers
npm install ethers
npm pkg set type=module
npm install --save-dev http-server
```

O `package.json` registra as dependências; `package-lock.json` registra as versões resolvidas; `node_modules` contém os pacotes instalados. Em um clone do projeto já configurado, basta executar `npm ci`.

### Arquivos e responsabilidades

```text
DiplomaChain/
├── contracts/VerificacaoDiplomas.sol
├── scripts/deploy.js
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── contrato.json
├── hardhat.config.js
├── package.json
└── package-lock.json
```

- `hardhat.config.js`: define o compilador 0.8.20, plugin Ethers e redes local/simulada.
- `deploy.js`: conecta à rede, implanta o contrato, aguarda a confirmação e gera o `contrato.json` com endereço e ABI.
- `index.html`: estrutura da interface e campos de interação.
- `style.css`: identidade visual, responsividade e estados das notificações.
- `app.js`: conexão, permissões, geração do hash e chamadas ao contrato.

### Comandos para executar

```bash
# Compilar o contrato
npx hardhat compile

# Terminal 1: iniciar a blockchain e manter aberto
npx hardhat node
```

```bash
# Terminal 2: implantar o contrato na rede local
npx hardhat run scripts/deploy.js --network localhost

# Iniciar o servidor web na raiz do projeto
npx http-server . -p 5500 -a 127.0.0.1 -c-1
```

Abrir `http://127.0.0.1:5500/frontend/` no navegador com MetaMask. O servidor web e a blockchain precisam continuar executando.

### Configuração do MetaMask

| Campo | Valor |
|---|---|
| Nome da rede | Hardhat Local |
| RPC | `http://127.0.0.1:8545` |
| Chain ID | `31337` |
| Moeda | ETH |
| Block Explorer | Em branco |

Importamos as três primeiras contas do Hardhat pela opção **Add wallet → Import an account → Using a private key**: Account #0 (Administrador), #1 (Unifacisa) e #2 (Empresa). São contas públicas de teste, com ETH fictício. Nunca enviar fundos reais nem publicar chaves privadas pessoais.

<a id="secao-6"></a>

## 🔗 6. Como o JavaScript se conecta ao contrato

```javascript
const provider = new ethers.BrowserProvider(window.ethereum);
const signer = await provider.getSigner();
const contrato = new ethers.Contract(address, abi, signer);
```

O `provider` permite consultar a rede; o `signer` representa a conta que autoriza operações; `Contract` disponibiliza as funções Solidity no JavaScript. O endereço e a ABI vêm do `contrato.json`.

- `eth_requestAccounts`: solicita autorização de acesso à carteira.
- `eth_chainId`: verifica a rede conectada.
- `accountsChanged` e `chainChanged`: detectam alterações no MetaMask e atualizam a página.
- `async/await`: aguarda respostas assíncronas; `try/catch/finally`: trata erros e libera a interface após operações.

### Leitura x escrita

```javascript
// Leitura: consulta o estado sem enviar uma transação
const [existe, ativo, instituicao, data] =
    await contrato.consultarDiploma(hash);

// Escrita: solicita assinatura e aguarda confirmação
const transacao = await contrato.registrarDiploma(hash);
await transacao.wait();
```

As funções de escrita solicitam confirmação no MetaMask. A mensagem de sucesso deve aparecer após a confirmação, não apenas após o envio.

### ✨ Diferenciais implementados

1. **Permissões automáticas:** o site consulta `administrador()` e `instituicoesAutorizadas()` para exibir somente as áreas permitidas. A segurança efetiva continua no contrato.
2. **SHA-256 automático:** o PDF é lido com `arrayBuffer()`, processado por `crypto.subtle.digest("SHA-256", buffer)` e convertido em hexadecimal com prefixo `0x`. O PDF permanece no navegador.
3. **Feedback ao usuário:** mensagens de processamento, confirmação, sucesso e erro; botões desabilitados durante transações.

<a id="secao-7"></a>

## 🧪 7. Testes realizados na interface

| Teste | Resultado observado |
|---|---|
| Conectar administrador | Perfil e área administrativa exibidos |
| Autorizar e consultar instituição | Instituição autorizada |
| Trocar para a Unifacisa | Perfil institucional e registro disponíveis |
| Selecionar PDF e registrar | Hash gerado e transação confirmada |
| Consultar o mesmo PDF | Diploma registrado e ativo |
| Consultar outro PDF | Diploma não encontrado |
| Revogar e consultar novamente | Diploma revogado, com histórico preservado |
| Registrar hash duplicado | Operação bloqueada |
| Informar hash inválido | Mensagem de validação |
| Rejeitar transação no MetaMask | Mensagem de rejeição; documento não registrado |

| Estado | Existe | Ativo |
|---|---|---|
| 🟢 Registrado e ativo | `true` | `true` |
| 🟡 Revogado | `true` | `false` |
| 🔴 Não encontrado | `false` | `false` |

<a id="secao-8"></a>

## 🛠️ 8. Problemas encontrados e soluções

| Problema | Solução / aprendizado |
|---|---|
| `node` e `npm` não reconhecidos | Instalar Node.js e reabrir o terminal. |
| PowerShell bloqueou `npm.ps1` | Digitar `cmd` e executar os comandos no CMD, sem alterar a política de segurança. |
| MetaMask criou uma conta diferente | Usar Add wallet → Import an account, não Add account. |
| MetaMask não conectava à rede | Hardhat havia sido interrompido; reiniciar o nó e refazer o deploy. |
| Site continuava como administrador após trocar conta | Autorizar a nova conta para o site no MetaMask e atualizar a página. |
| Aviso de descontinuação de `network.connect()` | O deploy funcionou na versão usada; revisar a API ao atualizar dependências. |
| Avisos do npm audit | Analisar antes de produção; não executar `npm audit fix --force` indiscriminadamente. |

> ⚠️ **Atenção:** ao encerrar o Hardhat, a rede local em memória perde seu estado. Ao reiniciar, refazer o deploy e os cadastros. As carteiras importadas continuam no MetaMask. Não é necessário reinstalar as ferramentas.

<a id="secao-9"></a>

## 💡 9. Revisão rápida para apresentação

Clique em cada pergunta para revelar a resposta.

<details>
<summary>Por que usar blockchain?</summary>

Para preservar evidências de registro e facilitar verificação e rastreabilidade entre participantes.

</details>

<details>
<summary>Por que não salvar o PDF inteiro?</summary>

Para reduzir exposição de dados pessoais e custos de armazenamento.

</details>

<details>
<summary>Quem garante as permissões?</summary>

O contrato inteligente, por meio de `msg.sender`, `mapping` e `require`.

</details>

<details>
<summary>Por que revogar em vez de excluir?</summary>

Para invalidar o registro sem perder seu histórico.

</details>

<details>
<summary>Qual a diferença entre hash do PDF e hash da transação?</summary>

O primeiro identifica o conteúdo do documento; o segundo identifica uma transação blockchain.

</details>

<details>
<summary>O que mudou entre as fases?</summary>

Na primeira, interagimos pelo Remix. Na segunda, pela interface web integrada ao MetaMask e Hardhat.

</details>

### Limitações do protótipo

O sistema verifica a correspondência com um registro e seu status; não comprova isoladamente validade acadêmica, assinatura digital ou regularidade da instituição. Um documento não encontrado não é necessariamente falso. O contrato recebe hashes, não verifica se eles vieram de PDFs reais. Os testes foram manuais em ambiente local e não constituem auditoria de segurança para produção.

---

