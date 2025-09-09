# 💻 Desafio – Máquinas Virtuais no Microsoft Azure  

---

## 🎯 Objetivo do Desafio  
O objetivo deste desafio é **elaborar uma máquina virtual no ambiente do Microsoft Azure**, aplicando os conceitos estudados em aula e documentando o processo de forma clara e estruturada.  

Ao final, este material demonstra a criação, configuração e validação de uma VM, consolidando o aprendizado prático em **infraestrutura na nuvem**.  

---

## 📘 Introdução às Máquinas Virtuais no Azure  
As **Máquinas Virtuais (VMs) do Azure** são um dos serviços mais utilizados dentro da plataforma de nuvem da Microsoft. Elas permitem criar servidores virtuais que funcionam como computadores reais, mas totalmente hospedados na nuvem, oferecendo flexibilidade para rodar sistemas operacionais e aplicações sem depender de infraestrutura física local.  

São ideais para **testes, desenvolvimento, hospedagem de aplicações** e até **cargas de trabalho críticas**, trazendo o melhor da **infraestrutura como serviço (IaaS)**.  

---

## ⚡ Conceitos Fundamentais  

### 🔹 SLA (Service Level Agreement)  
O **SLA** é o acordo de nível de serviço oferecido pelo Azure, que garante percentuais mínimos de disponibilidade:  
- **VM em instância única**: **99,9%**  
- **VMs em Conjuntos de Disponibilidade**: **99,95%**  
- **VMs distribuídas em Zonas de Disponibilidade**: **99,99%**  

Esses números demonstram o compromisso do Azure em manter os serviços acessíveis e estáveis.  

### 🔹 Confiabilidade e Disponibilidade  
- **Confiabilidade**: capacidade de manter o serviço estável ao longo do tempo, com menos falhas inesperadas.  
- **Disponibilidade**: tempo em que o serviço permanece ativo, assegurado no Azure por **redundância geográfica**, **zonas de disponibilidade** e **balanceamento de carga**.  

### 🔹 Escalabilidade  
Possibilidade de **aumentar ou reduzir** os recursos da VM (CPU, memória, armazenamento) conforme a demanda, de forma flexível.  

### 🔹 Segurança  
Conjunto de recursos que garantem a proteção dos dados e acessos:  
- **Firewalls** e **criptografia**;  
- **Controle de acesso baseado em função (RBAC)**;  
- Integração com **Azure Active Directory**.  

### 🔹 Governança  
Uso de políticas e regras para:  
- **Controlar custos**;  
- **Garantir conformidade**;  
- **Gerenciar o uso de recursos** na nuvem.  

### 🔹 Gerenciamento  
### 🔹 Gerenciamento  
O **gerenciamento de VMs no Azure** é flexível, permitindo que a criação e administração sejam feitas de diferentes maneiras:  
- **Portal do Azure** (interface gráfica no navegador);  
- **Azure CLI** (linha de comando multiplataforma);  
- **Azure PowerShell** (comandos para automação em Windows e outras plataformas);  
- **APIs e templates ARM** (para automação e infraestrutura como código).  

Essa variedade garante que o usuário escolha o método mais adequado conforme sua necessidade, seja para aprendizado, administração rápida ou automação em larga escala.  
 

### 🔹 Modelo de Custos  
O Azure utiliza o modelo **OPEX (Operational Expenditure)**:  
- Você paga apenas pelo que consome (ex.: horas de uso, armazenamento, tráfego).  
- Evita grandes investimentos iniciais (**CAPEX**).  

---

## ☁️ Etapas Realizadas  

### 🔹 1. Acesso ao Portal do Azure  
- Realizado login no [Portal do Azure](https://portal.azure.com/).  

### 🔹 2. Criação da Máquina Virtual  
- Caminho: **Máquinas Virtuais** > **Criar** > **Máquina Virtual do Azure**.  
- Configurações aplicadas:  
  - **Nome da VM**: `myVM`  
  - **Imagem**: *Windows Server 2022 Datacenter – Azure Edition*  
  - **Usuário administrador**: `azureuser`  
  - **Portas liberadas**: `RDP (3389)` e `HTTP (80)`  

### 🔹 3. Conexão à VM  
- Download do arquivo `.rdp` no Portal do Azure.  
- Conexão via **Remote Desktop** utilizando as credenciais definidas.  

### 🔹 4. Instalação do Servidor Web IIS  
Na VM, foi aberto o **PowerShell** e executado o comando:  
```powershell
Install-WindowsFeature -name Web-Server -IncludeManagementTools
