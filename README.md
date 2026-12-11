# Laboratório AWS — Configuração Manual de Rede e Computação (VPC + EC2)

Este repositório contém a documentação técnica e as evidências de execução da atividade obrigatória do módulo intermediário da jornada **Capacita (IREDE)**.

O objetivo do projeto é configurar manualmente, via Console Web da AWS, uma infraestrutura básica de rede e computação, conectando os recursos necessários para viabilizar o acesso seguro via SSH a uma instância EC2 a partir da internet.

---

## 1. Resumo da Arquitetura Provisionada

| Recurso | Nome Sugerido | Configuração Principal |
| :--- | :--- | :--- |
| **VPC** | `vpc-lab` | Bloco CIDR `10.0.0.0/16` |
| **Sub-rede Pública** | `subnet-publica-lab` | Bloco CIDR `10.0.1.0/24` com atribuição automática de IPv4 público |
| **Internet Gateway** | `igw-lab` | Anexado à `vpc-lab` |
| **Tabela de Rotas** | `rt-publica-lab` | Rota padrão `0.0.0.0/0` apontando para o `igw-lab`, associada à `subnet-publica-lab` |
| **Security Group** | `sg-ssh-lab` | Regra de entrada liberando SSH (porta `22`) exclusivamente para `My IP` (`/32`) |
| **Instância EC2** | `ec2-lab` | AMI Amazon Linux 2, tipo elegível ao Free Tier (`t2.micro` / `t3.micro`), acesso via par de chaves `.pem` |

---

## 2. Relatório Técnico: O Papel de Cada Recurso

### 2.1. VPC (Virtual Private Cloud)
A **VPC** é uma rede virtual logicamente isolada dentro da nuvem da AWS, funcionando como o perímetro privado onde toda a infraestrutura do ambiente de testes é hospedada. Ao definir o bloco CIDR `10.0.0.0/16`, reserva-se uma faixa de endereçamento IP privado (até 65.536 endereços) exclusiva para os recursos provisionados internamente, garantindo isolamento em relação a outras contas e ambientes na nuvem.

### 2.2. Sub-rede Pública (Subnet)
Uma **sub-rede** segmenta o espaço de endereçamento da VPC em faixas menores vinculadas a uma Zona de Disponibilidade (AZ) específica — neste laboratório, utilizando o bloco `10.0.1.0/24`. Uma sub-rede é classificada como **pública** quando atende a duas condições em conjunto: possui rota direta para a internet por meio de um Internet Gateway e está configurada para atribuir automaticamente um endereço IPv4 público às instâncias lançadas nela (*Auto-assign public IPv4 address*).

### 2.3. Internet Gateway (IGW)
O **Internet Gateway** é um componente gerenciado, altamente disponível e escalável que atua como a porta de entrada e saída entre a VPC e a internet pública. Além de viabilizar o tráfego externo, o IGW executa de forma transparente a tradução de endereços (NAT 1:1) entre o endereço IP privado da instância dentro da VPC e o seu endereço IPv4 público acessível externamente.

### 2.4. Tabela de Rotas (Route Table)
A **Tabela de Rotas** contém o conjunto de regras que determina para onde o tráfego de rede originado nas sub-redes associadas deve ser encaminhado. Por padrão, toda tabela possui uma rota local (`10.0.0.0/16` → `local`) para comunicação interna na VPC. Ao adicionar a rota padrão `0.0.0.0/0` direcionada ao Internet Gateway e associar explicitamente essa tabela à sub-rede `10.0.1.0/24`, habilita-se o roteamento de pacotes de e para a internet.

### 2.5. Security Group
O **Security Group** atua como um firewall virtual *stateful* (com estado) aplicado no nível da interface de rede da instância EC2, controlando o tráfego de entrada (*Inbound*) e de saída (*Outbound*). Por ser *stateful*, o tráfego de resposta de uma conexão de entrada autorizada é permitido automaticamente. Neste ambiente, a restrição da porta `22` (SSH) exclusivamente para o IP público da máquina administradora (`My IP`) aplica o princípio do menor privilégio, evitando expor o serviço de administração remota a tentativas de acesso não autorizadas de terceiros.

### 2.6. Instância EC2 (Elastic Compute Cloud)
A **instância EC2** representa a camada de computação do ambiente: um servidor virtual executado na infraestrutura da AWS com o sistema operacional **Amazon Linux 2**. Inserida na sub-rede pública e protegida pelo Security Group criado, a instância utiliza criptografia assimétrica (par de chaves `.pem`) para autenticar o usuário `ec2-user` via protocolo SSH, dispensando o uso de senhas convencionais.

### 2.7. Fluxo Completo de Conexão
Quando o comando SSH é executado no terminal local, a requisição sai pela internet até o IP público da instância, entra na VPC pelo **Internet Gateway**, é encaminhada à **sub-rede pública** conforme a **Tabela de Rotas**, passa pela validação de origem e porta do **Security Group** e, por fim, é autenticada pelo serviço SSH da **instância EC2** por meio da chave privada `.pem`.

---

## 3. Evidências de Execução

> **Instrução:** Crie uma pasta chamada `prints` na raiz do repositório, salve suas capturas de tela com os nomes indicados abaixo (ou ajuste os caminhos) e remova esta nota antes de enviar.

### 3.1. VPC Criada
![VPC criada](./prints/01-vpc.png)

### 3.2. Sub-rede Pública
![Sub-rede pública](./prints/02-sub-rede.png)

### 3.3. Tabela de Rotas e Associação de Sub-rede
![Tabela de rotas](./prints/03-tabela-rotas.png)

### 3.4. Security Group (Regras de Entrada)
![Security Group](./prints/04-security-group.png)

### 3.5. Instância EC2 em Execução
![Instância EC2 em execução](./prints/05-ec2-running.png)

### 3.6. Acesso SSH Funcionando
Comando utilizado para validação no terminal:

```bash
chmod 400 chave-lab.pem
ssh -i chave-lab.pem ec2-user@<IP_PUBLICO_DA_INSTANCIA>
```

![Acesso SSH funcionando](./prints/06-acesso-ssh.png)

---

## 4. Considerações Finais

Todos os recursos foram provisionados manualmente pelo Console Web da AWS, validando na prática a integração entre rede e computação. Após a coleta das evidências e a confirmação do acesso SSH, a instância EC2 foi encerrada (*Terminated*) como boa prática de gerenciamento de custos na nuvem.

---
**Autor(a):** Kayro Rafael Freitas Brasil  
**Data:** 11/2026
