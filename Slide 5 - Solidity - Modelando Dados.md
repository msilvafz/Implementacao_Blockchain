# 📚 Solidity — Modelando dados

## 📑 Sumário

- [Struct](#1-struct)
- [Array](#2-array)
- [Mapping](#3-mapping)
- [Array × Mapping](#4-array--mapping)
- [Events](#5-events)
- [Modelo integrado](#6-modelo-integrado)
- [Atividade](#7-atividade)
- [Revisão](#8-revisão)

## 1. Struct

Uma `struct` agrupa atributos relacionados em um tipo personalizado. É o molde de um objeto.

```solidity
struct Certificado {
    string aluno;
    string curso;
    uint cargaHoraria;
    bool valido;
}
```

| Campo | Tipo | Exemplo |
|---|---|---|
| aluno | string | Marina |
| curso | string | Blockchain |
| cargaHoraria | uint | 60 |
| valido | bool | true |

<details><summary>❓ Uma struct cria automaticamente vários certificados?</summary>

Não. Ela define o tipo; precisamos de uma variável ou coleção para armazenar instâncias.
</details>

## 2. Array

Coleção ordenada de elementos do mesmo tipo. Permite acesso por índice, listagem e iteração.

```solidity
Certificado[] public certificados;

function adicionar(Certificado memory c) public {
    certificados.push(c);
}
```

- `push(c)` adiciona ao final do array dinâmico em storage.
- `.length` informa a quantidade de elementos.
- O primeiro índice é zero.

<details><summary>❓ Qual o problema de buscar um ID em milhares de certificados sem índice auxiliar?</summary>

Pode ser necessário percorrer todos os elementos, aumentando o trabalho e, em uma transação, o consumo de gas.
</details>

## 3. Mapping

Associa uma chave a um valor. Exemplo: ID 1024 → certificado de Marina.

```solidity
mapping(uint => Certificado) public certificados;

function cadastrar(uint id, Certificado memory c) public {
    certificados[id] = c;
}
```

> [!WARNING]
> Complemento técnico: uma chave não cadastrada retorna os valores padrão do tipo. Atribuir novamente a mesma chave sobrescreve o valor. O mapping não possui `.length` nem enumeração automática.

<details><summary>❓ É necessário percorrer o mapping para consultar o ID 1024?</summary>

Não. Basta acessar `certificados[1024]`.
</details>

## 4. Array × Mapping

| Característica | Array | Mapping |
|---|---|---|
| Acesso | Índice | Chave |
| Ordem | Sim | Não definida |
| Tamanho | `.length` | Sem `.length` |
| Enumeração | Sim | Não diretamente |
| Uso | Listar | Buscar por ID |

**Por que combinar?** O mapping guarda os certificados; o array guarda os IDs para enumeração.

<details><summary>❓ Array também permite acesso direto?</summary>

Sim, quando o índice é conhecido. Buscar por um ID arbitrário sem conhecer o índice é uma necessidade diferente.
</details>

## 5. Events

Eventos registram acontecimentos em logs que aplicações externas podem acompanhar para construir históricos, interfaces e notificações.

```solidity
event CertificadoEmitido(uint id, string aluno, address emissor);

function emitir(uint id, string memory aluno) public {
    // grava o certificado...
    emit CertificadoEmitido(id, aluno, msg.sender);
}
```

`event` declara o evento; `emit` registra sua ocorrência.

> [!NOTE]
> Complemento técnico: emitir um evento não salva automaticamente um certificado no estado. Logs não substituem variáveis de storage e são descartados se a execução que os gerou for revertida.

<details><summary>❓ Para que serve um evento de emissão?</summary>

Permitir que aplicações externas identifiquem a emissão, por exemplo para atualizar a interface ou criar uma notificação.
</details>

## 6. Modelo integrado

```mermaid
flowchart TD
    A[Cadastro de certificado] --> B[Struct: agrupa os dados]
    B --> C[Mapping: guarda por ID]
    B --> D[Array: guarda os IDs]
    C --> E[Event: registra emissão]
    D --> E
    E --> F[Aplicação externa]
```

### Código completo — exemplo complementar

Os slides apresentam trechos separados e uma versão reduzida da struct. O exemplo abaixo reúne os conceitos, mantém a carga horária e o emissor do evento dos primeiros exemplos e adiciona uma verificação de IDs duplicados. Não foi compilado ou executado nesta revisão.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract RegistroCertificados {
    struct Certificado {
        string aluno;
        string curso;
        uint cargaHoraria;
        bool valido;
    }

    mapping(uint => Certificado) public certificados;
    mapping(uint => bool) public existe;
    uint[] public ids;

    event CertificadoEmitido(uint indexed id, string aluno, address emissor);

    function cadastrar(uint id, string memory aluno,
        string memory curso, uint cargaHoraria) public {
        require(!existe[id], "ID ja cadastrado");
        certificados[id] = Certificado(aluno, curso, cargaHoraria, true);
        existe[id] = true;
        ids.push(id);
        emit CertificadoEmitido(id, aluno, msg.sender);
    }

    function consultar(uint id) public view returns (Certificado memory) {
        require(existe[id], "ID inexistente");
        return certificados[id];
    }

    function listarIds() public view returns (uint[] memory) {
        return ids;
    }
}
```

⚠️ Exemplo didático: qualquer conta pode cadastrar. Controle de acesso será assunto da próxima aula. `existe` separa a existência do registro de sua validade. Em uma aplicação real, evite expor dados pessoais desnecessários na blockchain e prefira listagem paginada para coleções grandes.

## 7. Atividade

**Parte A:** criar struct, cadastrar por ID com mapping, guardar lista de IDs e emitir evento.

**Parte B — análise:**

<details><summary>Por que mapping é melhor para consultar pelo ID?</summary>

Porque permite acesso direto à chave sem buscar sequencialmente em uma lista.
</details>

<details><summary>Por que ainda precisamos de array?</summary>

Para listar e percorrer os IDs, já que o mapping não enumera suas chaves automaticamente.
</details>

<details><summary>Que informação deve aparecer no evento?</summary>

No exemplo da aula, ID, aluno e endereço do emissor. Em produção, deve-se minimizar dados pessoais nos logs.
</details>

## 8. Revisão

| Palavra-chave | Memorize |
|---|---|
| struct | Molde de dados |
| array | Coleção ordenada |
| push | Adicionar ao final |
| mapping | Chave → valor |
| event | Declaração de acontecimento |
| emit | Registro do acontecimento |
| msg.sender | Chamador imediato |

<details><summary>1. Qual estrutura agrupa tipos diferentes em um objeto?</summary>

Struct.
</details>
<details><summary>2. Um mapping possui length?</summary>

Não.
</details>
<details><summary>3. Emitir um evento altera automaticamente o certificado?</summary>

Não. O registro em storage precisa de uma operação própria.
</details>
<details><summary>4. O que acontece ao cadastrar novamente a mesma chave sem validação?</summary>

O valor anterior é sobrescrito.
</details>
<details><summary>5. Qual a diferença entre consultar e cadastrar?</summary>

Consultar pode ser uma call sem alteração persistente; cadastrar exige uma transação bem-sucedida para persistir os dados.
</details>
