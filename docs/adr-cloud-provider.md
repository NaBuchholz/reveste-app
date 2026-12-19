# ADR — Estratégia de hospedagem e provedor de nuvem

| Campo | Valor |
| --- | --- |
| Status | Proposta |
| Data | 2026-12-18 |
| Issue | [#17 — Definir estratégia de hospedagem e provedor de nuvem](https://github.com/NaBuchholz/reveste-app/issues/17) |
| Identificador da ADR | A definir na [issue #14](https://github.com/NaBuchholz/reveste-app/issues/14) |

## Contexto

O ReVeste é um projeto de portfólio, desenvolvido por quatro pessoas, com uma responsável por DevOps. O aplicativo Android (React Native/Expo) será distribuído separadamente da API ASP.NET Core. A infraestrutura deve permitir Docker, GitHub Actions, Terraform, PostgreSQL, armazenamento de imagens e observabilidade, com desembolso mensal de **R$ 0** durante o MVP.

Aceitamos cold start e indisponibilidade temporária típica de uma demonstração. Priorizamos serviços gerenciados, simplicidade operacional, aprendizado em cloud, portabilidade e controle de custos. Há possibilidade de benefício estudantil, ainda a confirmar na assinatura.

### Cenário de comparação

Hipóteses de planejamento, não medições nem garantias:

- 50 usuárias ativas/dia; 90.000 requisições à API/mês.
- API: 0,5 vCPU, 1 GiB de memória; 60 h/mês de atividade faturável em serviços com scale-to-zero.
- PostgreSQL: 730 h/mês, 32 GiB SSD, instância única, sem alta disponibilidade.
- 1 GB de imagens; 30.000 leituras/mês. Para estimativa conservadora, até 10.000 gravações, 10.000 listagens e 10.000 outras operações.
- Tráfego estimado de imagens: 15 GB/mês, sem cache. Logs: 1,2 GB/mês, retenção de 30 dias.
- Regiões de referência nos EUA; uma implantação de demonstração.

## Alternativas consideradas

| Recurso | Azure (East US) | AWS (us-east-1) | GCP (us-central1) |
|---|---|---|---|
| API | Container Apps Consumption | ECS + Fargate | Cloud Run (por requisição) |
| PostgreSQL | Flexible Server B1ms | RDS db.t4g.micro | Cloud SQL db-g1-small |
| Fotografias | Blob Storage Hot LRS | S3 Standard | Cloud Storage Standard regional |
| Imagens Docker | GHCR | GHCR | GHCR público |
| Observabilidade | Azure Monitor / Log Analytics | CloudWatch | Cloud Logging |
| Benefícios iniciais | Azure for Students: US$ 100/12 meses e cotas elegíveis | Até US$ 200 em créditos; plano gratuito até 6 meses | US$ 300/90 dias, para novos clientes elegíveis |

### Estimativa mensal sem créditos promocionais

Valores em USD, com franquias recorrentes aplicáveis, sem impostos.

| Componente | Azure | AWS | GCP |
|---|---:|---:|---:|
| API | 0,00 | 18,02 | 0,00 |
| PostgreSQL (computação) | 12,41 | 11,68 | 25,55 |
| Banco (32 GiB SSD) | 3,68 | 3,68 | 5,44 |
| Backup (até 32 GiB) | 0,00 | 0,00 | 2,56 |
| Object Storage | 0,14 | 0,14 | 0,08 |
| Load Balancer e IPv4 | 0,00* | 27,38 | 0,00* |
| Registry e ingestão básica de logs | 0,00 | 0,00 | 0,00 |
| **Subtotal** | **16,23** | **60,90** | **33,63** |

*Ingress gerenciado incluído no cenário; não significa que todo tráfego/rede seja gratuito. Na AWS, o subtotal inclui uma tarefa Fargate ativa 730 h/mês, ALB e três IPv4 públicos, antes de LCUs, com a tarefa em subnet pública e acesso de entrada restrito ao ALB, banco privado e sem NAT Gateway. Reduzir ECS a zero requer mecanismo próprio de reativação; não equivale ao scale-to-zero HTTP do Azure/GCP.

**Detalhamento GCP:** Cloud Run consome 108.000 vCPU-s, 216.000 GiB-s e 90.000 requisições, abaixo das cotas de 180.000, 360.000 e 2 milhões. Com CPU fracionada, usar concorrência 1, cobrança por requisição e ambiente de primeira geração. Cloud SQL db-g1-small (1,7 GiB, CPU compartilhada) custa US$ 0,035/h; SSD: US$ 0,17/GiB/mês; backups efetivamente usados: US$ 0,08/GiB/mês. Considera-se 32 GiB de backup para orçamento conservador. A opção db-f1-micro (0,6 GiB, US$ 0,0105/h) reduz o subtotal para **US$ 15,74/mês**, mas tem menos memória e precisa de teste de carga; ambas as classes compartilhadas não têm SLA de Cloud SQL. As operações reais de imagens podem caber no Free Tier; o cenário conservador excede em 15 mil operações Classe A (US$ 0,075) e fica dentro de armazenamento, Classe B e tráfego elegíveis. Cloud Logging inclui 50 GiB/projeto/mês. GHCR público pode ser usado diretamente; imagens privadas exigiriam integração via Artifact Registry.

**Limitações:** estimativas manuais e preços regionais sujeitos a mudança. O total Azure de US$ 15,59 exibido na sessão da calculadora não foi reconciliado com os componentes; por isso, usamos a soma verificável de US$ 16,23. Não foram dimensionados segredos, tráfego adicional, DNS/domínio, impostos, IA, notificações, estado remoto do Terraform ou ambientes paralelos. Não há garantia de custo zero real. O Cloud SQL possui ainda teste de até 30 dias quando elegível, não equivalente a gratuidade permanente.

## Decisão proposta

Adotar **Azure** para o primeiro ambiente de MVP, condicionado à confirmação da elegibilidade do Azure for Students e das cotas necessárias. Utilizar Container Apps (Consumption, mínimo zero), PostgreSQL Flexible Server B1ms, Blob Storage Hot LRS, GitHub Container Registry (GHCR) e Azure Monitor. Usar GitHub Actions para CI/CD e Terraform para a infraestrutura.

## Justificativa

Menor carga operacional para a responsável de DevOps, aderência ao backend containerizado e melhor horizonte inicial de benefícios estudantis. O GCP permanece alternativa competitiva, sobretudo com Cloud Run, mas o PostgreSQL é pago após o período promocional. A arquitetura ECS/Fargate analisada na AWS acrescenta custos e trabalho de rede. O GHCR favorece portabilidade e integração com o repositório.

Se o benefício não for confirmado ou houver risco de desembolso, adiar o provisionamento e reavaliar a alternativa; não migrar automaticamente para uma assinatura paga.

## Consequências

- Menos administração de servidores, mantendo aprendizado de IaC, CI/CD, IAM, containers e observabilidade.
- Cold start, ausência de alta disponibilidade e redundância local são trade-offs aceitáveis apenas no ambiente de demonstração.
- Aplicar armazenamento privado, acesso mínimo, segredos protegidos, backups e teste de restauração; não aceitar perda de dados reais sem plano de recuperação.
- Configurar alertas de consumo, limites técnicos (réplicas, logs e uploads) e revisar créditos regularmente; alertas de orçamento não garantem bloqueio de cobranças.
- Reavaliar antes da entrada de usuárias reais, do vencimento do benefício ou do aumento da carga. Planejar região, custo pós-benefício, disponibilidade e recuperação. Nenhum recurso foi provisionado.

## Referências

Consultadas em 2026-12-18:

- [Azure for Students](https://azure.microsoft.com/pt-br/free/students/), [Container Apps](https://azure.microsoft.com/pt-br/pricing/details/container-apps/), [Blob Storage](https://azure.microsoft.com/pt-br/pricing/details/storage/blobs/), [Monitor](https://azure.microsoft.com/pt-br/pricing/details/monitor/), [backup PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore).
- [AWS Free Tier](https://aws.amazon.com/free/free-tier-faqs/), [Fargate](https://aws.amazon.com/fargate/pricing/), [ELB](https://aws.amazon.com/elasticloadbalancing/pricing/), [VPC](https://aws.amazon.com/vpc/pricing/), [RDS](https://aws.amazon.com/rds/postgresql/pricing/), [RDS referência db.t4g.micro](https://cloud-credits.org/prices/rds/db-t4g-micro), [RDS gp3 referência](https://clowdey.ai/aws-bill/rds/rds-gp3-storage/), [S3](https://aws.amazon.com/s3/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/).
- [Google Cloud Free Program](https://docs.cloud.google.com/free/docs/free-cloud-features), [Cloud Run](https://cloud.google.com/run/pricing?hl=pt-br), [Cloud Run CPU](https://docs.cloud.google.com/run/docs/configuring/services/cpu), [Cloud SQL](https://cloud.google.com/sql/pricing?hl=en), [Cloud SQL trial](https://docs.cloud.google.com/sql/docs/postgres/free-trial-instance), [Cloud Storage](https://cloud.google.com/storage/pricing), [Cloud Logging](https://cloud.google.com/products/observability/pricing), [deploy Cloud Run](https://docs.cloud.google.com/run/docs/deploying).
- [GitHub Container Registry — cobrança](https://docs.github.com/en/billing/concepts/product-billing/github-packages).

