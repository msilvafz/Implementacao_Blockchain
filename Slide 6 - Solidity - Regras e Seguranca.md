# 🔐 Solidity — Regras e Segurança

## 📑 Sumário
- [Segurança](#seguranca)
- [Require](#require)
- [Owner e modifier](#owner)
- [Tratamento de erros](#erros)
- [Fluxo de segurança](#fluxo)
- [Caça aos problemas](#problemas)
- [Código completo](#codigo)
- [Revisão](#revisao)

<a id="seguranca"></a>
## 1. 🔐 Segurança

| Conceito | Objetivo |
|---|---|
| Integridade | Evitar estados inválidos. |
| Autorização | Permitir ações somente a quem tem permissão. |
| Previsibilidade | Falhar claramente quando uma regra não é satisfeita. |

Uma função `public` pode ser chamada externamente, mas ainda pode exigir autorização. Visibilidade não é autorização.

<details><summary>Por que um contrato funcional não é necessariamente seguro?</summary>

Porque pode aceitar entradas inválidas ou permitir operações por usuários não autorizados.
</details>

<a id="require"></a>
## 2. ✅ Require

`require(condicao, "Mensagem")` permite continuar somente se a condição for verdadeira. Caso contrário, reverte a execução.

```solidity
require(bytes(aluno).length > 0, "Aluno obrigatorio");
require(certificados[id].emissor == address(0), "ID ja existe");
```

A primeira regra impede nomes vazios (não impede nomes compostos apenas por espaços). A segunda utiliza o endereço zero como indicador de inexistência, desde que o cadastro sempre grave um emissor não nulo e preserve esse indicador após invalidar.

> [!WARNING]
> Uma transação revertida desfaz alterações de estado e logs da execução revertida, mas o gas consumido normalmente continua sendo cobrado.

<details><summary>O que acontece se a condição do require for falsa?</summary>

A execução reverte, sem persistir suas alterações.
</details>

<a id="owner"></a>
## 3. 👑 Owner e Modifier

```solidity
address public owner;
constructor() {
    owner = msg.sender;
}
modifier somenteOwner() {
    require(msg.sender == owner, "Nao autorizado");
    _;
}
function invalidar(uint id) public somenteOwner {
    certificados[id].valido = false;
}
```

- `owner`: variável definida pelo desenvolvedor para identificar o administrador.
- `msg.sender`: chamador imediato da função.
- `modifier`: reutiliza regras em diferentes funções.
- `_;`: ponto de execução do corpo da função.

O trecho do slide não verifica se o ID existe; a versão completa abaixo acrescenta essa validação.

<details><summary>Public significa que qualquer usuário pode concluir a operação?</summary>

Não. A função pode ser chamada, mas suas validações podem rejeitar a execução.
</details>

<a id="erros"></a>
## 4. 🚨 Require × Revert × Assert

| Recurso | Uso |
|---|---|
| `require` | Validar entradas, permissões e condições. |
| `revert` | Interromper explicitamente a execução. |
| `assert` | Verificar invariantes internas que deveriam sempre ser verdadeiras. |

```solidity
require(idade >= 18, "Menor de idade");
if (idade < 18) revert("Menor de idade");
assert(totalEmitidos == ids.length);
```

Exemplos ilustrativos; as variáveis devem ser declaradas no contrato correspondente.

### Custom errors

```solidity
error NaoAutorizado(address usuario);
// Dentro de uma função ou modifier:
if (msg.sender != owner) {
    revert NaoAutorizado(msg.sender);
}
```

Erros personalizados possuem nome e parâmetros tipados. Como complemento, podem reduzir o custo de gas em comparação com mensagens textuais.

<details><summary>Qual recurso deve validar entradas comuns: assert ou require?</summary>

Require. Assert é voltado a invariantes internas.
</details>

<a id="fluxo"></a>
## 5. 🛡️ Fluxo de segurança

```mermaid
flowchart TD
    A[Chamada] --> B{Entrada válida?}
    B -->|Sim| C{Usuário autorizado?}
    C -->|Sim| D{Estado permite?}
    D -->|Sim| E[Altera estado]
    E --> F[Emite evento]
    B -->|Não| G[Reverte]
    C -->|Não| G
    D -->|Não| G
```

<a id="problemas"></a>
## 6. 🔎 Caça aos problemas — atividade dos slides

| Risco | Solução possível |
|---|---|
| ID sobrescrito | Verificar existência antes do cadastro. |
| Nome vazio | Validar comprimento com require. |
| Qualquer pessoa invalida | Restringir com owner e modifier. |
| ID inexistente pode ser invalidado | Validar existência. |
| Ausência de evento | Declarar event e utilizar emit. |
| Emissão sem autorização (risco adicional) | Restringir emissão a um emissor autorizado. |

<a id="codigo"></a>
## 7. 💻 Código completo — complemento didático

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract RegistroCertificadosSeguro {
    struct Certificado {
        string aluno;
        address emissor;
        bool valido;
    }

    address public owner;
    mapping(uint => Certificado) public certificados;
    uint[] public ids;

    error NaoAutorizado(address usuario);
    event CertificadoEmitido(uint indexed id, string aluno, address emissor);
    event CertificadoInvalidado(uint indexed id);

    constructor() {
        owner = msg.sender;
    }

    modifier somenteOwner() {
        if (msg.sender != owner) revert NaoAutorizado(msg.sender);
        _;
    }

    function emitir(uint id, string memory aluno) public somenteOwner {
        require(bytes(aluno).length > 0, "Aluno obrigatorio");
        require(certificados[id].emissor == address(0), "ID ja existe");
        certificados[id] = Certificado(aluno, msg.sender, true);
        ids.push(id);
        emit CertificadoEmitido(id, aluno, msg.sender);
    }

    function invalidar(uint id) public somenteOwner {
        require(certificados[id].emissor != address(0), "ID inexistente");
        require(certificados[id].valido, "Ja invalidado");
        certificados[id].valido = false;
        emit CertificadoInvalidado(id);
    }
}
```

A implementação reúne os conceitos e adota a decisão didática de restringir emissão e invalidação ao owner. Não foi compilada ou auditada. Em produção, não publique dados pessoais de alunos em uma rede pública sem avaliar privacidade e requisitos legais.

<a id="revisao"></a>
## 8. 🧠 Revisão

<details><summary>1. Qual é a diferença entre owner e msg.sender?</summary>

Owner é o administrador armazenado; msg.sender é o chamador imediato.
</details>
<details><summary>2. O que significa _; em um modifier?</summary>

Marca o ponto de execução do corpo da função.
</details>
<details><summary>3. Qual a diferença entre require e revert?</summary>

Require testa uma condição e reverte se falsa; revert interrompe explicitamente a execução.
</details>
<details><summary>4. Para que serve assert?</summary>

Verificar invariantes internas, não validar entradas comuns.
</details>
<details><summary>5. Por que não usar apenas valido para verificar existência?</summary>

Um ID inexistente e um certificado invalidado podem ter valido igual a false. É necessário distinguir existência de validade.
</details>
<details><summary>6. Event impede uma ação não autorizada?</summary>

Não. Ele registra acontecimentos; as validações controlam a autorização.
</details>
<details><summary>7. O que é um custom error?</summary>

Um erro nomeado que pode receber parâmetros tipados e ser utilizado com revert.
</details>
<details><summary>8. Qual é o fluxo recomendado nos slides?</summary>

Validar entrada, autorização e estado; realizar alteração e emitir evento.
</details>