# 🌐 Slide 2 — Desafios dos Sistemas Distribuídos

## 1. 🧩 Principais desafios e soluções

| Desafio | Significado | Solução |
|---|---|---|
| Heterogeneidade | Diferentes tecnologias trabalhando juntas. | Middleware. |
| Concorrência | Acesso simultâneo a recursos compartilhados. | Multithreading, programação assíncrona e sincronização. |
| Falhas | Componentes podem parar de funcionar. | Redundância e replicação. |
| Escalabilidade | Crescimento sem comprometer excessivamente o desempenho. | Balanceamento de carga. |
| Ordenação de eventos | Dificuldade de determinar a sequência dos acontecimentos. | Relógios físicos e lógicos. |
| Sistemas abertos | Permitir extensões e integração de tecnologias. | Interfaces publicadas e padrões. |
| Transparência | Ocultar a complexidade da distribuição. | Abstração da distribuição. |

**Middleware:** camada intermediária que permite a comunicação entre tecnologias diferentes. Exemplos: Kafka, RabbitMQ e CORBA.

## 2. ⚠️ Tratamento de falhas

| Técnica | Função |
|---|---|
| Detecção | Identificar falhas. |
| Mascaramento | Ocultar os efeitos da falha. |
| Tolerância | Continuar funcionando apesar da falha. |
| Recuperação | Restaurar um estado válido. |
| Redundância | Manter recursos alternativos. |

- **Replicação:** manter cópias de dados ou serviços.
- **Heartbeat:** mensagens periódicas para verificar se um componente está ativo.
- **Failover:** substituição da primária pela secundária em caso de falha.
- **Balanceamento de carga:** distribuir requisições entre servidores.

> [!WARNING]
> Ausência de heartbeat não confirma uma falha: pode haver atraso na rede.

## 3. 🔐 Segurança

| Pilar (CID) | Objetivo |
|---|---|
| Confidencialidade | Impedir acesso não autorizado. |
| Integridade | Impedir alterações indevidas. |
| Disponibilidade | Garantir acesso quando necessário. |

**DoS:** ataque que busca tornar um serviço indisponível. **DDoS:** variante originada de múltiplas fontes.

**Split Brain:** partes da rede perdem comunicação e atuam como autoridades independentes, podendo gerar dados conflitantes.

**Quórum:** quantidade mínima de participantes necessária para confirmar uma decisão. Para maioria simples: `Q = piso(N/2) + 1`.

| Servidores | Quórum de maioria |
|---:|---:|
| 3 | 2 |
| 5 | 3 |
| 7 | 4 |

Exemplo: em uma divisão de cinco servidores em grupos de três e dois, apenas o grupo de três possui maioria.

**Eleição de líder:** coordena operações e leituras; exige protocolo adequado para garantir consistência.

## 4. 👁️ Tipos de transparência

| Tipo | O que oculta? |
|---|---|
| Localização | Onde o recurso está. |
| Concorrência | Acessos simultâneos. |
| Replicação | Existência de múltiplas cópias. |
| Falha | Falhas e recuperação. |
| Mobilidade | Mudanças de localização. |
| Desempenho | Ajustes para melhorar o desempenho. |
| Escalabilidade | Crescimento da infraestrutura. |

⚠️ Sistema aberto não significa necessariamente código aberto.

## 5. 🎯 Revisão rápida

<details>
<summary>O que resolve a heterogeneidade?</summary>

Middleware.
</details>

<details>
<summary>Qual a diferença entre redundância e replicação?</summary>

Redundância mantém recursos alternativos; replicação mantém cópias de dados ou serviços.
</details>

<details>
<summary>O que é Split Brain e como evitá-lo?</summary>

Partes isoladas atuam como autoridades independentes. Quórum e coordenação de liderança ajudam a evitá-lo.
</details>

<details>
<summary>Qual o quórum de maioria em seis servidores?</summary>

Quatro servidores.
</details>

<details>
<summary>Qual pilar é afetado por DoS?</summary>

Disponibilidade.
</details>

<details>
<summary>Qual a diferença entre relógios físicos e lógicos?</summary>

Físicos aproximam horários reais; lógicos representam a ordem dos eventos.
</details>
