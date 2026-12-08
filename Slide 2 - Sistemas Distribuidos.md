# 📚 Desafios e Soluções em Sistemas Distribuídos

## 📑 Sumário

- [Estudo de caso](#1-estudo-de-caso)
- [Heterogeneidade](#2-heterogeneidade)
- [Concorrência](#3-concorrência)
- [Tratamento de falhas](#4-tratamento-de-falhas)
- [Escalabilidade](#5-escalabilidade)
- [Segurança](#6-segurança)
- [Ordenação de eventos](#7-ordenação-de-eventos)
- [Sistemas abertos](#8-sistemas-abertos)
- [Transparência](#9-transparência)
- [Revisão rápida](#10-revisão-rápida)

## 1. Estudo de caso

🚗 **MeLeva!** é um sistema de caronas universitárias: motoristas oferecem caronas em um feed e passageiros aceitam conforme suas necessidades. Inicialmente, o serviço funciona em um único servidor. Conforme cresce, surgem desafios de comunicação, acesso simultâneo, falhas e desempenho.

## 2. Heterogeneidade

🧩 É a diversidade de tecnologias que precisam funcionar em conjunto: redes (IP), hardware, sistemas operacionais, linguagens de programação e implementações de diferentes desenvolvedores.

**Solução: middleware**, uma camada intermediária de software que facilita a comunicação entre componentes diferentes. Exemplos citados na aula: CORBA, Apache Kafka, RabbitMQ (Rabbit no slide) e Apache Thrift.

```mermaid
flowchart LR
    A[Aplicação Java] <--> B[Middleware]
    B <-->|Rede| C[Middleware]
    C <--> D[Aplicação Python]
```

💡 Exemplo: um celular Android e um iPhone podem acessar o mesmo serviço MeLeva! usando interfaces e protocolos compatíveis.

<details>
<summary>❓ Qual é a função do middleware?</summary>

Facilitar a comunicação e a interoperabilidade entre componentes que utilizam tecnologias diferentes.
</details>

## 3. Concorrência

🔄 Ocorre quando múltiplos usuários ou processos acessam recursos compartilhados em períodos sobrepostos.

**Soluções apresentadas:** multithreading (múltiplas threads) e programação assíncrona (permite avançar outras tarefas enquanto se aguarda uma operação).

💡 Se duas pessoas solicitarem a última vaga de uma carona, o sistema precisa coordenar as operações para impedir uma reserva duplicada. Como complemento, operações atômicas ou mecanismos de sincronização podem proteger esse recurso.

> [!IMPORTANT]
> Concorrência não é necessariamente paralelismo: tarefas concorrentes podem progredir de forma intercalada. Multithreading e programação assíncrona, por si sós, não garantem consistência dos dados.

<details>
<summary>❓ Qual problema pode surgir quando dois usuários reservam a mesma vaga?</summary>

Uma condição de corrida, caso o resultado dependa da ordem de operações concorrentes sem coordenação adequada.
</details>

## 4. Tratamento de falhas

⚠️ Falhas são esperadas em sistemas distribuídos. O objetivo é reduzir seu impacto e aumentar a disponibilidade.

| Técnica | Função | Exemplo |
|---|---|---|
| Detecção | Identificar uma falha | Detectar um bug ou suspeitar de servidor indisponível |
| Mascaramento | Ocultar o efeito da falha | Retransmitir uma mensagem perdida |
| Tolerância | Manter o serviço correto, ainda que parcialmente, apesar da falha | Usar outro servidor |
| Recuperação | Restaurar um estado válido | Retroceder uma operação após falha |
| Redundância | Dispor de recursos alternativos | Duas rotas entre roteadores |

Nota: o slide 9 exemplifica tolerância também com um aviso de indisponibilidade ao usuário; tecnicamente, o aviso sozinho não garante continuidade do serviço.

### Replicação primária e secundária

Uma réplica primária atende às requisições; uma secundária pode assumir quando a primária falha (failover). Isso exige coordenação e dados adequadamente replicados.

### 💓 Heartbeat

Mensagens periódicas usadas para verificar se um componente continua respondendo. A ausência de resposta dentro de um limite de tempo (timeout) gera uma **suspeita de falha**.

```mermaid
flowchart TD
    A[Verificar heartbeat] --> B{Resposta no prazo?}
    B -->|Sim| C[Continuar monitorando]
    B -->|Não| D[Suspeitar de falha]
    D --> E[Verificar condições para failover]
    E --> F[Promover secundária se for seguro]
```

> [!WARNING]
> Ausência de heartbeat não comprova falha: pode haver atraso de rede. Promover uma secundária sem coordenação pode deixar duas primárias ativas, causando Split Brain.

<details>
<summary>❓ Qual a diferença entre redundância e replicação?</summary>

Redundância é manter recursos alternativos; replicação é manter cópias de dados ou serviços em componentes distintos.
</details>

<details>
<summary>❓ Um heartbeat ausente prova que o servidor caiu?</summary>

Não. A mensagem pode estar atrasada ou perdida.
</details>

## 5. Escalabilidade

📈 Capacidade de permanecer eficiente diante de um crescimento significativo no número de usuários e recursos.

Objetivos apresentados nos slides:

- Controlar o custo dos recursos físicos: idealmente, se um servidor atende 20 usuários, dois atenderiam 40.
- Controlar a perda de desempenho com o crescimento dos dados.
- Evitar o esgotamento de recursos, como endereços IPv4 (32 bits).
- Evitar gargalos, como uma estrutura de consulta centralizada (exemplo do DNS na aula).

A tabela histórica do slide 14 mostra o forte crescimento da quantidade de computadores e servidores Web entre 1993 e 2005, ilustrando a necessidade de escalabilidade.

**Balanceamento de carga:** distribuir requisições entre servidores disponíveis. A aula apresenta a replicação ativa, com múltiplos servidores participando do atendimento/processamento, em contraste com uma única primária recebendo tudo. Réplicas que mantêm estado precisam de coordenação.

```mermaid
flowchart LR
    A[Clientes] --> B[Balanceador de carga]
    B --> C[Servidor 1]
    B --> D[Servidor 2]
    B --> E[Servidor 3]
```

Complemento: escalabilidade vertical aumenta os recursos de uma máquina; horizontal adiciona máquinas. A capacidade não cresce necessariamente de forma linear.

<details>
<summary>❓ Por que ter servidores secundários de reserva não resolve automaticamente a sobrecarga?</summary>

Porque, se apenas a primária atende requisições, ela continua sendo um gargalo. É necessário distribuir o trabalho quando a arquitetura permitir.
</details>

## 6. Segurança

🔐 A segurança da informação possui três pilares (CID):

| Pilar | Objetivo | Exemplo |
|---|---|---|
| Confidencialidade | Impedir acesso não autorizado | Proteger dados pessoais |
| Integridade | Evitar alterações indevidas | Impedir mudanças não autorizadas em reservas |
| Disponibilidade | Permitir acesso quando necessário | Manter o serviço acessível |

### 🧠 Split Brain

Ocorre quando partes de um sistema deixam de se comunicar e passam a atuar como se fossem autoridades independentes, podendo gerar estados conflitantes.

💡 No MeLeva!, dois grupos isolados podem aceitar passageiros diferentes para a mesma vaga.

### Quórum

No exemplo da aula, uma operação só é efetivada com confirmação da maioria dos servidores. Para uma maioria simples: **Q = piso(N/2) + 1**.

| Servidores | Quórum de maioria |
|---:|---:|
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |
| 6 | 4 |
| 7 | 4 |

```mermaid
flowchart TD
    A[5 servidores] --> B[Rack 1: 3 servidores]
    A --> C[Rack 2: 2 servidores]
    B ---|Comunicação interrompida| C
    B --> D[Possui maioria]
    C --> E[Não possui maioria]
```

No cenário do slide 19, apenas o grupo com 3 servidores pode atingir o quórum de maioria, seguindo um protocolo adequado. O grupo com 2 não deve confirmar novas operações que exigem essa maioria.

### Eleição de líder

Mesmo com quórum de escrita, uma réplica pode fornecer dados desatualizados. A solução apresentada no slide 20 é consultar um líder para leitura. Tecnicamente, o protocolo precisa garantir que o líder ainda é válido e possui o estado necessário para uma leitura consistente.

> [!IMPORTANT]
> Quórum é um número mínimo de participantes exigido por um protocolo; não é sempre maioria simples. Quórum sozinho não constitui um protocolo completo de consenso.

### DoS e DDoS

**DoS (Denial of Service):** ataque que busca tornar um serviço indisponível, por exemplo, sobrecarregando seus recursos. DDoS é a variante distribuída, originada de múltiplas fontes (complemento). Existem técnicas de mitigação, mas não uma proteção universal.

<details>
<summary>❓ Em uma rede de 5 servidores dividida em grupos de 3 e 2, qual pode atingir a maioria?</summary>

O grupo de 3 servidores.
</details>

<details>
<summary>❓ Quórum de escrita garante que toda leitura seja atualizada?</summary>

Não. Uma réplica pode estar desatualizada; são necessárias regras de leitura e coordenação adequadas.
</details>

<details>
<summary>❓ Qual pilar da segurança é diretamente afetado por um DoS?</summary>

Disponibilidade.
</details>

## 7. Ordenação de eventos

⏱️ Como não existe um relógio global perfeitamente sincronizado, determinar a ordem dos acontecimentos é um desafio.

| Abordagem | Objetivo |
|---|---|
| Sincronização de relógios físicos | Aproximar os horários reais das máquinas |
| Relógios lógicos | Representar a ordem lógica/causal dos eventos, sem depender da hora real |

💡 Para confirmar uma carona, o sistema precisa respeitar a ordem lógica entre a solicitação e sua confirmação.

<details>
<summary>❓ O que importa em um relógio lógico?</summary>

A ordenação lógica dos eventos, não o horário físico exato.
</details>

## 8. Sistemas abertos

🔓 Sistemas que podem ser estendidos ou reimplementados de diferentes maneiras, com suas principais interfaces publicadas.

Permitem integrar componentes heterogêneos de diferentes fornecedores, desde que sua compatibilidade com os padrões publicados seja testada e verificada.

💡 Uma API documentada do MeLeva! permite que outros desenvolvedores criem clientes compatíveis.

> [!NOTE]
> Sistema aberto não significa necessariamente código aberto, acesso irrestrito ou ausência de segurança.

<details>
<summary>❓ Qual característica permite a integração de componentes de fornecedores diferentes?</summary>

Interfaces publicadas e padrões compatíveis, com conformidade verificada.
</details>

## 9. Transparência

👁️ Ocultar do usuário, quando possível, a complexidade da distribuição, apresentando o serviço como um sistema coerente.

Os sete tipos listados nos slides 24 e 25 estão explicados abaixo, com exemplos complementares:

| Tipo | O que oculta | Exemplo |
|---|---|---|
| Localização | Onde está o recurso | Acessar caronas sem saber onde está o servidor |
| Concorrência | Acesso simultâneo de outros usuários | Reservas coordenadas sem intervenção do usuário |
| Replicação | Existência de múltiplas cópias | Consultar dados sem escolher uma réplica |
| Falha | Falhas e recuperação, quando possível | Outra réplica assume o atendimento |
| Mobilidade | Mudança de localização de recursos ou clientes | Continuar usando o serviço após mudar de rede, quando suportado |
| Desempenho | Reconfiguração para melhorar o desempenho | Ajuste automático da distribuição de carga |
| Escalabilidade | Expansão da infraestrutura sem mudanças na aplicação do usuário | Adicionar servidores sem exigir atualização do cliente |

<details>
<summary>❓ Qual transparência esconde a existência de cópias de dados?</summary>

Transparência de replicação.
</details>

<details>
<summary>❓ Qual a diferença entre transparência de localização e mobilidade?</summary>

Localização oculta onde o recurso está; mobilidade oculta mudanças nessa localização.
</details>

## 10. Revisão rápida

| Desafio | Solução ou objetivo principal |
|---|---|
| Heterogeneidade | Middleware e interoperabilidade |
| Concorrência | Multithreading, programação assíncrona e coordenação |
| Falhas | Heartbeat, redundância, replicação e recuperação |
| Escalabilidade | Distribuição de carga e recursos |
| Split Brain | Quórum e coordenação de liderança |
| Ordenação | Relógios físicos sincronizados ou lógicos |
| Sistemas abertos | Interfaces publicadas e padrões |
| Transparência | Ocultar a complexidade da distribuição |
