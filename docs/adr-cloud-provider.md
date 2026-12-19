# ADR — Estratégia de hospedagem e provedor de nuvem

| Campo | Valor |
| --- | --- |
| Status | Proposta — desenvolvimento local; provedor cloud adiado |
| Data | 2026-12-18 |
| Última atualização | 2026-12-19 |
| Issue | [#17 — Definir estratégia de hospedagem e provedor de nuvem](https://github.com/NaBuchholz/reveste-app/issues/17) |
| Identificador da ADR | A definir na [issue #14](https://github.com/NaBuchholz/reveste-app/issues/14) |

## Contexto

O ReVeste é um projeto de portfólio desenvolvido por quatro pessoas, com uma responsável por DevOps. O aplicativo Android (React Native/Expo) e a API ASP.NET Core são aplicações distintas. Precisamos permitir que a equipe desenvolva, integre e teste o MVP sem depender de uma infraestrutura cloud contratada.

O orçamento mensal disponível é **R$ 0**. Não foi possível obter acesso ao Azure for Students neste momento. Embora Azure, AWS e GCP tenham sido avaliados, não há garantia de que os benefícios promocionais estejam disponíveis nem de que cubram todos os custos.

## Alternativas consideradas

| Alternativa | Benefícios | Limitações |
| --- | --- | --- |
| Desenvolvimento local com Docker Compose | Sem contratação de cloud; ambiente reproduzível e autonomia da equipe | Cada integrante executa seu ambiente; sem API pública compartilhada |
| Azure Container Apps + PostgreSQL | Execução sob demanda, menor carga operacional e benefícios estudantis quando elegível | Depende de acesso à assinatura e orçamento pós-benefícios |
| AWS ECS + Fargate + RDS | Aprendizado de redes, IAM e containers gerenciados | Maior custo e complexidade na arquitetura analisada |
| GCP Cloud Run + Cloud SQL | Execução sob demanda e franquias recorrentes | Cloud SQL recorrente pago; créditos temporários |

Os critérios são custo, elegibilidade a benefícios, facilidade operacional, compatibilidade com ASP.NET Core e PostgreSQL, automação CI/CD, portabilidade e aprendizado de DevOps. A comparação detalhada e os custos de cloud permanecem no apêndice.

## Decisão

### Fase 1 — Desenvolvimento e testes locais

Adotar infraestrutura local containerizada, sem provisionar recursos em nuvem nem depender de uma assinatura paga.

| Componente | Estratégia inicial |
| --- | --- |
| Aplicativo | React Native + Expo, executado em emulador ou dispositivo Android |
| API | ASP.NET Core em imagem Docker |
| Banco de dados | PostgreSQL em container, com volume persistente |
| Ambiente local | Docker Compose, com configuração via variáveis de ambiente |
| Registry | GitHub Container Registry (GHCR) |
| Automação | GitHub Actions |
| Armazenamento de imagens | Implementação local ou emulador de armazenamento, a definir quando o upload for implementado |
| Observabilidade | Logs estruturados da aplicação, logs dos containers e health check |

O ambiente poderá ser iniciado com `docker compose up -d`, após a implementação do Compose e sua documentação. A API e o PostgreSQL deverão comunicar-se pela rede do Compose; o banco não precisa ser exposto à internet. Usar dados fictícios para desenvolvimento e QA, configuração por ambiente e credenciais locais não versionadas.

**Pipeline de backend:** restaurar dependências, compilar, executar testes, construir a imagem Docker e publicar imagens versionadas no GHCR a partir de branches/eventos autorizados. A publicação da imagem não é um deploy.

**Pipeline de mobile:** instalar dependências, executar lint e testes, gerar um APK de teste instalável, autônomo e assinado para distribuição interna, e disponibilizá-lo como artefato do GitHub Actions. Não é necessário publicar na Google Play nesta fase. Configurar a URL da API para o ambiente de teste; no emulador Android, `10.0.2.2` referencia a máquina hospedeira. No dispositivo físico, utilizar o endereço da máquina que executa a API na mesma rede ou outro ambiente de teste autorizado. HTTP local deve ser limitado ao build de desenvolvimento; não incluir segredos no aplicativo.

A equipe de QA deverá executar seu próprio backend local, ou ter acesso autorizado a um backend de teste. Um APK não contém nem disponibiliza a API.

### Fase 2 — Publicação do MVP

**Adiar formalmente a escolha definitiva do provedor de nuvem** e o provisionamento até a preparação da publicação do MVP. Azure permanece como candidato preferencial da pesquisa inicial, condicionado à viabilidade financeira e à confirmação dos benefícios; AWS e GCP continuam alternativas.

Nessa fase, reavaliar os custos e condições vigentes, provisionar a infraestrutura escolhida com Terraform, configurar CD, segurança, armazenamento persistente, observabilidade e backups, além de gerar o AAB para eventual publicação no Google Play.

A decisão deverá ser revisada antes de contratar serviços pagos, disponibilizar uma API pública ou receber dados de usuárias reais. Se o orçamento continuar indisponível, manter a execução local e documentar a necessidade de uma estratégia de publicação alternativa.

## Justificativa

A estratégia local elimina o bloqueio causado pelo acesso indisponível ao benefício estudantil e permite o desenvolvimento paralelo de backend, mobile e QA. Docker, GHCR e GitHub Actions preservam os objetivos de portfólio de automação, reprodutibilidade, testes e entrega de artefatos.

A separação entre aplicação e infraestrutura facilita uma futura migração para cloud sem comprometer o MVP com um fornecedor antes de validar o orçamento. O uso do Azure é uma preferência técnica de pesquisa, não uma contratação ou escolha definitiva.

## Consequências

### Positivas

- Desenvolvimento imediato, sem contratação de infraestrutura cloud nem dependência de créditos.
- Ambiente local reproduzível e builds Android disponíveis para QA.
- Imagens Docker versionadas, testes automatizados e preparação para o futuro CD.
- Menor carga operacional inicial para a única responsável por DevOps.

### Limitações e riscos

- Não haverá API pública ou ambiente compartilhado disponível continuamente; integrantes e QA precisarão de um backend local acessível.
- Dados de ambientes locais são independentes; volumes persistentes não substituem backups.
- Configurações, URLs e credenciais devem ser segregadas por ambiente. Não expor dados reais, chaves ou portas desnecessárias.
- A futura implantação requer validação de custos (inclusive rede, segredos e tráfego), autorização da equipe, testes de desempenho, segurança e disponibilidade. A equipe deve revisar benefícios e limites antes de provisionar; alertas não garantem bloqueio de cobranças.
- O uso do GitHub Actions e GHCR deve permanecer dentro das condições gratuitas vigentes. Não há garantia de custo zero após a publicação do MVP.

## Apêndice — Pesquisa de provedores para a fase de publicação

Esta pesquisa foi realizada em 2026-12-18 e **não representa uma infraestrutura contratada**. Os valores devem ser revisados antes do deploy.

### Cenário de comparação

Hipóteses de planejamento, não medições nem garantias:

- 50 usuárias ativas/dia; 90.000 requisições à API/mês.
- API: 0,5 vCPU, 1 GiB de memória; 60 h/mês de atividade faturável em serviços com scale-to-zero.
- PostgreSQL: 730 h/mês, 32 GiB SSD, instância única, sem alta disponibilidade.
- 1 GB de imagens; 30.000 leituras/mês. Para estimativa conservadora, até 10.000 gravações, 10.000 listagens e 10.000 outras operações.
- Tráfego estimado de imagens: 15 GB/mês, sem cache. Logs: 1,2 GB/mês, retenção de 30 dias.
- Regiões de referência nos EUA; uma implantação de demonstração.

### Serviços e estimativas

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

## Referências

Consultadas em 2026-12-18:

- [Azure for Students](https://azure.microsoft.com/pt-br/free/students/), [Container Apps](https://azure.microsoft.com/pt-br/pricing/details/container-apps/), [Blob Storage](https://azure.microsoft.com/pt-br/pricing/details/storage/blobs/), [Monitor](https://azure.microsoft.com/pt-br/pricing/details/monitor/), [backup PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore).
- [AWS Free Tier](https://aws.amazon.com/free/free-tier-faqs/), [Fargate](https://aws.amazon.com/fargate/pricing/), [ELB](https://aws.amazon.com/elasticloadbalancing/pricing/), [VPC](https://aws.amazon.com/vpc/pricing/), [RDS](https://aws.amazon.com/rds/postgresql/pricing/), [RDS referência db.t4g.micro](https://cloud-credits.org/prices/rds/db-t4g-micro), [RDS gp3 referência](https://clowdey.ai/aws-bill/rds/rds-gp3-storage/), [S3](https://aws.amazon.com/s3/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/).
- [Google Cloud Free Program](https://docs.cloud.google.com/free/docs/free-cloud-features), [Cloud Run](https://cloud.google.com/run/pricing?hl=pt-br), [Cloud Run CPU](https://docs.cloud.google.com/run/docs/configuring/services/cpu), [Cloud SQL](https://cloud.google.com/sql/pricing?hl=en), [Cloud SQL trial](https://docs.cloud.google.com/sql/docs/postgres/free-trial-instance), [Cloud Storage](https://cloud.google.com/storage/pricing), [Cloud Logging](https://cloud.google.com/products/observability/pricing), [deploy Cloud Run](https://docs.cloud.google.com/run/docs/deploying).
- [GitHub Container Registry — cobrança](https://docs.github.com/en/billing/concepts/product-billing/github-packages).
- [Expo — geração de APK para testes](https://docs.expo.dev/build-reference/apk/), [GitHub Actions — artefatos](https://docs.github.com/en/actions/tutorials/store-and-share-data), [Android Emulator — endereçamento de rede](https://developer.android.com/studio/run/emulator-networking-address), [Expo — variáveis de ambiente](https://docs.expo.dev/guides/environment-variables/) (consultadas em 2026-12-19).
