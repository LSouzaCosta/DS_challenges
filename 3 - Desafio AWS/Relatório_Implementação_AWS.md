# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 22/01/2026
Empresa: Abstergo Industries (Farmácia Virtual – Projeto Fictício)
Responsável: Lucas S. Costa

---

## Introdução

Este relatório apresenta o processo de implementação de serviços em nuvem na empresa Abstergo Industries, no contexto do desenvolvimento de uma **plataforma virtual para uma farmácia fictícia, utilizando a infraestrutura da **Amazon Web Services (AWS).

O objetivo do projeto foi selecionar e descrever 3 serviços da AWS que contribuíssem para a redução imediata de custos, escalabilidade da aplicação e maior eficiência operacional, simulando desafios reais encontrados no mercado.

---

## Descrição do Projeto

O projeto de implementação foi dividido em 3 etapas, cada uma focada em um serviço específico da AWS, conforme descrito a seguir:

### Etapa 1:

* Nome da ferramenta: Amazon EC2 (Elastic Compute Cloud)
* Foco da ferramenta: Hospedagem da aplicação web da farmácia virtual
* Descrição de caso de uso:
  O Amazon EC2 será utilizado para hospedar o backend e o frontend da plataforma da farmácia virtual. A escolha desse serviço permite iniciar com instâncias de baixo custo, ajustando a capacidade conforme a demanda. Dessa forma, evitou-se a necessidade de investimentos iniciais elevados em servidores físicos e toda a infraestrutura necessária para seu uso e manutenção, garantindo flexibilidade e economia.

---

### Etapa 2:

* Nome da ferramenta: Amazon RDS (Relational Database Service)
* Foco da ferramenta: Gerenciamento do banco de dados da aplicação
* Descrição de caso de uso:
  O Amazon RDS foi considerado para armazenar dados como cadastro de clientes, produtos farmacêuticos, pedidos e histórico de compras. Com esse serviço gerenciado, eliminou-se a necessidade de manutenção manual do banco de dados, como backups e atualizações, reduzindo custos operacionais e riscos de falhas.

---

### Etapa 3:

* Nome da ferramenta: Amazon S3 (Simple Storage Service)
* Foco da ferramenta: Armazenamento de arquivos e imagens da plataforma
* Descrição de caso de uso:
  O Amazon S3 foi apontado para armazenar imagens de produtos, documentos e arquivos estáticos da farmácia virtual. Esse serviço oferece alta durabilidade, baixo custo e pagamento sob demanda, sendo uma alternativa mais econômica em comparação ao armazenamento local em servidores.

---

## Conclusão

A implementação dos serviços AWS na empresa Abstergo Industries proporcionará redução de custos imediata, maior escalabilidade, segurança dos dados e simplicidade no gerenciamento da infraestrutura.

Com o uso do Amazon EC2, RDS e S3, a farmácia virtual se tornará capaz de crescer de forma sustentável, pagando apenas pelos recursos utilizados. Recomenda-se a utilização desses serviços e a avaliação futura de novas soluções AWS, como CloudWatch e Load Balancer, para aprimorar ainda mais a performance e a confiabilidade da plataforma numa futura expansão.

---

Assinatura do Responsável pelo Projeto:

Lucas S. Costa