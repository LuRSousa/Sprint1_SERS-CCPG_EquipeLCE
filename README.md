# ChargeGrid Intelligence
### Gestão Inteligente de Energia para Mobilidade Elétrica Comercial
> EV Challenge 2026 — FIAP | Turma 1CCPG
 
---
 
## Equipe
 
| Nome | RM |
|---|---|
| Caio Henrique Ferraz da Silva | RM568992 |
| Enzo Caruso Peter | RM570908 |
| Leonardo Figueredo dos Santos | RM573653 |
| Leonardo Robert Maulicino | RM570329 |
| Lucas Ramos de Sousa | RM573901 |
 
---
 
## Problema e Justificativa
 
O problema central reside na **gestão ineficiente de infraestruturas de recarga em larga escala**. Atualmente, eletropostos comerciais operam de forma isolada da matriz energética do edifício, causando picos de demanda que sobrecarregam a rede elétrica e elevam os custos.
 
**Justificativa:** A mobilidade elétrica só é verdadeiramente sustentável se a fonte de energia for limpa. Nosso projeto justifica-se pela necessidade de integrar a **Geração Distribuída** ao consumo imediato dos veículos, mitigando o impacto ambiental de fontes não renováveis e otimizando a resiliência da rede elétrica urbana.
 
---
 
## Proposta e Funcionamento
 
Nossa proposta consiste em um ecossistema de **Gestão Inteligente de Energia** que integra hardware GoodWe e software desenvolvido pela equipe.
 
### Fluxo de Funcionamento
 
```
[Painéis Fotovoltaicos]
        ↓
[Inversores GoodWe] → Captação e monitoramento em tempo real
        ↓
[Sensores Inteligentes] → Análise do consumo atual do edifício
        ↓
[Algoritmo DLB] → Cálculo do excedente energético disponível
        ↓
[Eletropostos OCPP] → Distribuição priorizada aos veículos elétricos
        ↓
[Ciclo Sustentável] → Priorização de janelas de alta incidência solar
```
 
1. **Captação:** O sistema monitora a geração em tempo real dos painéis fotovoltaicos através dos inversores GoodWe.
2. **Análise de Demanda:** Sensores inteligentes medem o consumo atual do edifício.
3. **Processamento (DLB):** O algoritmo de Dynamic Load Balancing calcula o excedente energético disponível.
4. **Distribuição:** A energia é direcionada aos veículos elétricos de forma priorizada, ajustando a potência de recarga em milissegundos para nunca exceder a capacidade contratada.
5. **Ciclo Sustentável:** O sistema prioriza janelas de alta incidência solar para carregar os veículos com energia gerada localmente, reduzindo a injeção e posterior retirada da rede (Net Metering), o que diminui perdas de transmissão.
---
 
## Tecnologias Utilizadas e Justificativa Sustentável
 
### Inversores e Hardware GoodWe
Escolhidos por sua alta eficiência na conversão DC/AC e capacidade nativa de integração com sistemas de geração fotovoltaica distribuída. Isso permite o aproveitamento direto do excedente solar, reduzindo a pegada de carbono do transporte.
 
### Protocolo OCPP 2.0.1
Justifica-se pela promoção da **Sustentabilidade Tecnológica**. Ao evitar o lock-in, garantimos a longevidade da infraestrutura, permitindo atualizações de software sem a necessidade de substituição de hardware, o que reduz o descarte de resíduos eletrônicos.
 
### Algoritmos em Python (IA Preditiva)
Fundamentam a **Eficiência Energética**. Ao prever janelas de geração solar, a tecnologia garante que o consumo coincida com a produção limpa, otimizando o uso de recursos renováveis intermitentes.
 
---
 
## Princípios de Sustentabilidade e Energias Renováveis
 
A fundamentação do projeto baseia-se em quatro pilares acadêmicos:
 
### 1. Eficiência Energética
O projeto aplica o conceito de "consumo inteligente", onde o sistema gerencia a carga para evitar o estresse da rede nacional. Ao achatar a curva de demanda do edifício (**Peak Shaving**), reduzimos a necessidade de acionamento de usinas termelétricas de reserva.
 
### 2. Geração Distribuída
Nossa solução transforma o prédio em um produtor ativo. Ao consumir a energia no exato local de produção (**Self-Consumption**), eliminamos as perdas térmicas comuns no transporte de energia por longas distâncias através das linhas de transmissão.
 
### 3. Resiliência de Rede
Através do DLB, o sistema protege a infraestrutura elétrica local contra falhas por sobrecarga, permitindo que a transição energética ocorra de forma segura sem exigir reformas estruturais agressivas.
 
### 4. Integração de Fontes Intermitentes (Net Metering)
Utilizamos a lógica de compensação de energia para garantir que, mesmo em momentos de variação na irradiação solar, o sistema gerencie as baterias dos EVs como cargas flexíveis, harmonizando a oferta intermitente com a demanda constante por mobilidade.
 
---
 
## Impactos Esperados
 
| Dimensão | Impacto |
|---|---|
| **Técnico** | Estabilização da carga via Dynamic Load Balancing (DLB) |
| **Econômico** | Redução de custos operacionais ao priorizar energia gerada localmente, sem custos adicionais de geração incremental |
| **Ambiental** | Redução da dependência da rede elétrica convencional em horários de pico e descarbonização real da matriz de transporte |
 
---
