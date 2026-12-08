# 🔐 Slide 6 — Solidity: Regras e Segurança

## 1. 🛡️ Segurança

Um contrato funcional não é necessariamente seguro.

| Conceito | Objetivo |
|---|---|
| Integridade | Evitar estados inválidos. |
| Autorização | Restringir ações a pessoas autorizadas. |
| Previsibilidade | Falhar claramente quando uma regra não é satisfeita. |

## 2. ⚔️ Require × Revert × Assert

| Recurso | Função |
|---|---|
| `require` | Validar entradas, permissões e condições; reverte se falsa. |
| `revert` | Interromper explicitamente a execução. |
| `assert` | Verificar invariantes internas que deveriam sempre ser verdadeiras. |

```solidity
require(idade >= 18, "Menor de idade");
if (idade < 18) revert("Menor de idade");
assert(totalEmitidos == ids.length);
```

⚠️ Uma transação revertida desfaz alterações e logs, mas o gas consumido normalmente continua sendo cobrado.

## 3. 👑 Owner e Modifier

- `owner`: variável que identifica o administrador.
- `msg.sender`: endereço do chamador imediato.
- `modifier`: reutiliza regras em funções.
- `_;`: ponto de execução do corpo da função.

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

⚠️ `public` define visibilidade, não autorização. O trecho é ilustrativo e ainda precisa validar a existência do certificado.

## 4. 🚨 Custom Errors

Erros nomeados que podem receber parâmetros tipados e geralmente economizam gas em relação a mensagens textuais equivalentes.

```solidity
error NaoAutorizado(address usuario);

// Dentro de uma função:
if (msg.sender != owner) {
    revert NaoAutorizado(msg.sender);
}
```

## 5. 🔎 Problemas e soluções

| Problema | Solução |
|---|---|
| ID duplicado | Verificar existência. |
| Nome vazio | `require(bytes(aluno).length > 0, "Aluno obrigatorio");` |
| Usuário não autorizado | `owner` e `modifier`. |
| ID inexistente | Validar existência. |
| Ação sem registro | `event` e `emit`. |

⚠️ Um certificado inexistente e um invalidado podem ter `valido == false`. Existência e validade são diferentes.

## 6. 🔄 Fluxo de segurança

```mermaid
flowchart TD
    A[Chamada da função] --> B{Validações satisfeitas?}
    B -->|Sim| C[Altera estado]
    C --> D[Emite evento]
    B -->|Não| E[Reverte execução]
```

**Memorize:** validar entrada, autorização e estado antes de alterar dados.

## 7. 🎯 Revisão rápida

<details>
<summary>❓ Qual a diferença entre require, revert e assert?</summary>

Require valida condições; revert interrompe explicitamente; assert verifica invariantes internas.
</details>

<details>
<summary>❓ Qual a diferença entre owner e msg.sender?</summary>

Owner é o administrador armazenado; msg.sender é o chamador imediato.
</details>

<details>
<summary>❓ Para que serve um modifier e o símbolo _;?</summary>

Reutiliza regras; _; indica onde executar o corpo da função.
</details>

<details>
<summary>❓ Public significa acesso irrestrito?</summary>

Não. Uma função pública pode exigir autorização.
</details>

<details>
<summary>❓ Uma transação revertida devolve todo o gas?</summary>

Não. O gas consumido normalmente é cobrado.
</details>

<details>
<summary>❓ Por que valido == false não prova inexistência?</summary>

Um certificado invalidado também pode ter esse valor.
</details>

