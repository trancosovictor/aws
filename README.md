# Projeto de Otimização de Infraestrutura AWS - Abstergo Industries

## 📄 Descrição do Projeto
Este projeto detalha a implementação estratégica de serviços da AWS (Amazon Web Services) com foco exclusivo em **redução de custos imediatos** e **segurança operacional**. A arquitetura foi desenhada para otimizar o armazenamento, automatizar a gestão de dados e fortalecer o perímetro de rede da empresa.

---

## 🛠️ Serviços Implementados

### 1. Amazon S3 Intelligent-Tiering
* **Foco:** Otimização automática de custos de armazenamento.
* **Caso de Uso:** Gestão de arquivos de vídeo (60-80GB) e backups com padrões de acesso imprevisíveis.
* **Funcionamento:** Move automaticamente objetos entre camadas de acesso frequente e infrequente com base no comportamento de uso, sem impacto na performance.

### 2. Amazon RDS (Relational Database Service)
* **Foco:** Gerenciamento e alta disponibilidade de bancos de dados relacionais.
* **Caso de Uso:** Hospedagem de motores PostgreSQL e MySQL com automação de tarefas críticas.
* **Benefícios:** Inclui patches automatizados, backups gerenciados e failover em múltiplas zonas de disponibilidade (Multi-AZ) para recuperação de desastres.

### 3. AWS Security Groups
* **Foco:** Firewall virtual estatal ao nível de instância.
* **Caso de Uso:** Controle granular de tráfego para instâncias EC2.
* **Segurança:** Proteção de servidores de aplicação e bancos de dados em sub-redes privadas, permitindo apenas tráfego autorizado em portas específicas.

---

## 💰 Projeção de Economia Mensal

| Recurso | Estratégia de Economia | Redução Estimada |
| :--- | :--- | :--- |
| **Armazenamento (S3)** | Transição automática para camadas infrequentes | ~36% |
| **Bancos de Dados (RDS)** | Redução de overhead operacional e licenciamento | ~29% |
| **Rede (Data Transfer)** | Bloqueio de tráfego desnecessário via Security Groups | Redução de Risco |

---

## 📐 Arquitetura de Rede Recomendada
Para máxima eficiência e segurança, a implementação segue o padrão de múltiplas camadas:

1.  **Sub-rede Pública:** Hospeda recursos de borda como NAT Gateways e servidores HTTP front-end.
2.  **Sub-rede Privada:** Hospeda **Servidores de Banco de Dados** e lógica de aplicação, isolados do acesso direto à internet.
3.  **Zonas de Disponibilidade:** Os recursos são distribuídos em múltiplas AZs dentro da VPC para garantir tolerância a falhas.

---

## 📝 Notas de Implementação
* **Backups EBS:** Configurados como **incrementais**, salvando apenas os blocos alterados desde o último snapshot para otimizar espaço e custo.
* **EBS st1 (HDD):** Utilizado para processamento de logs e Data Warehouse devido ao alto throughput e baixo custo.
* **Amazon EFS:** Utilizado como sistema de arquivos compartilhado (NFS) com replicação regional entre AZs.

---

**Responsável pelo Projeto:** [Seu Nome]  
**Empresa:** Abstergo Industries  
**Data:** 06/01/2026
