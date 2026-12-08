# 💻 Slide 5 — Solidity: Modelando Dados

## 1. 🧩 Conceitos fundamentais

| Recurso | Função | Memorize |
|---|---|---|
| `struct` | Agrupa atributos de diferentes tipos. | Molde |
| `array` | Armazena uma coleção ordenada. | Lista |
| `mapping` | Associa uma chave a um valor. | Dicionário |
| `event` | Registra acontecimentos em logs. | Notificação |

## 2. 🏗️ Struct

Cria um tipo de dado personalizado, agrupando atributos relacionados.

```solidity
struct Certificado {
    string aluno;
    string curso;
    uint cargaHoraria;
    bool valido;
}
```

⚠️ A struct define o molde dos dados, mas não cria automaticamente uma coleção.

## 3. ⚔️ Array × Mapping

**Principal comparação desta aula.**

```solidity
// Array
Certificado[] public lista;

// Mapping
mapping(uint => Certificado) public certificados;
```

| Característica | Array | Mapping |
|---|---|---|
| Acesso | Índice | Chave |
| Possui ordem? | Sim | Não definida |
| Possui `.length`? | Sim | Não |
| Permite listar todos? | Sim | Não diretamente |
| Principal utilização | Listagem | Busca por ID |

**Array:**
- `push()` adiciona ao final de um array dinâmico em storage.
- `.length` retorna a quantidade de elementos.
- O primeiro índice é `0`.

**Mapping:**
- `certificados[1024]` consulta diretamente pelo ID.
- Reutilizar uma chave sobrescreve seu valor.
- Uma chave inexistente retorna os valores padrão do tipo.

💡 **Por que utilizar os dois?** O mapping permite consultar pelo ID, enquanto o array permite listar todos os IDs.

## 4. 📢 Events

Registram acontecimentos do contrato para que aplicações externas possam acompanhá-los.

```solidity
event CertificadoEmitido(uint id, string aluno);

// Dentro de uma função:
emit CertificadoEmitido(id, aluno);
```

- `event`: declara o evento.
- `emit`: registra sua ocorrência.

⚠️ Eventos não substituem o armazenamento nas variáveis de estado.

## 5. 🔗 Modelo integrado

```mermaid
flowchart TD
    A[Struct: define os dados] --> B[Mapping: busca por ID]
    A --> C[Array: lista de IDs]
    B --> D[Event: registra emissão]
    C --> D
```

**Memorize:** Struct estrutura, Mapping encontra, Array lista e Event registra.

## 6. 🎯 Revisão rápida

<details>
<summary>Qual estrutura agrupa atributos de tipos diferentes?</summary>

Struct.
</details>

<details>
<summary>Por que combinar array e mapping?</summary>

Mapping permite buscar por chave; array permite listar os IDs.
</details>

<details>
<summary>Um mapping possui .length?</summary>

Não.
</details>

<details>
<summary>O que acontece ao reutilizar uma chave sem validação?</summary>

O valor anterior é sobrescrito.
</details>

<details>
<summary>Qual a diferença entre event e emit?</summary>

event declara o evento; emit registra sua ocorrência.
</details>

<details>
<summary>Emitir um evento salva automaticamente os dados no estado?</summary>

Não. O armazenamento exige uma operação própria.
</details>

