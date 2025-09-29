
### Script `user-data` 

```bash
#!/bin/bash

# Log de instalação: redireciona toda a saída para um arquivo e para o console
exec > >(tee /var/log/wordpress-install.log) 2>&1

echo "=== 🚀 INICIANDO INSTALAÇÃO AUTOMATIZADA DO WORDPRESS ==="
echo "Data/Hora: $(date)"

# --- ATENÇÃO: PREENCHA OS VALORES ABAIXO ANTES DE USAR! ---
# Substitua pelos dados do seu RDS e EFS.
EFS_ID="fs-xxxxxxxxxxxxxxxxx" # Ex: fs-0123456789abcdef
REGION="us-east-1"             # Ex: us-east-1
DB_NAME="wordpress_db"         # O nome do banco que o RDS criou
DB_USER="admin"                # Seu usuário master do RDS
DB_PASSWORD="SUA_SENHA_SEGURA" # Sua senha do RDS
DB_HOST="seu-endpoint-do-rds.xxxxxx.us-east-1.rds.amazonaws.com" # O endpoint do RDS

echo "========================================================"

# [1/6] Atualizar o sistema operacional
echo "[1/6] 📦 Atualizando pacotes do sistema..."
apt update -y
apt upgrade -y
echo "✅ Sistema atualizado."

# [2/6] Instalar dependências (Apache, PHP e cliente NFS)
echo "[2/6] 💻 Instalando Apache, PHP e dependências..."
apt install -y apache2 php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip nfs-common
echo "✅ Dependências instaladas."

# [3/6] Montar o sistema de arquivos EFS
echo "[3/6] 📁 Montando o sistema de arquivos EFS em /var/www/html..."
mkdir -p /var/www/html
chown www-data:www-data /var/www/html
# Monta o EFS no diretório web do Apache
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport ${EFS_ID}.efs.${REGION}.amazonaws.com:/ /var/www/html
# Adiciona a montagem ao fstab para persistir após reinicializações
echo "${EFS_ID}.efs.${REGION}.amazonaws.com:/ /var/www/html nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev 0 0" >> /etc/fstab
echo "✅ EFS montado com sucesso."

# [4/6] Baixar e configurar o WordPress (só na primeira vez)
echo "[4/6] 🌐 Verificando e instalando o WordPress..."
# Esta condição evita que o WordPress seja reinstalado toda vez que uma nova instância sobe
if [ ! -f /var/www/html/wp-config.php ]; then
    echo "WordPress não encontrado. Iniciando nova instalação..."
    cd /tmp
    wget https://wordpress.org/latest.tar.gz
    tar -xzf latest.tar.gz
    # Copia os arquivos do WordPress para o diretório montado do EFS
    cp -r wordpress/* /var/www/html/
    
    # Ajusta permissões
    chown -R www-data:www-data /var/www/html/
    
    # Cria e configura o wp-config.php a partir do arquivo de exemplo
    cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
    
    echo "Configurando wp-config.php com os dados do RDS..."
    sed -i "s/database_name_here/$DB_NAME/g" /var/www/html/wp-config.php
    sed -i "s/username_here/$DB_USER/g" /var/www/html/wp-config.php
    sed -i "s/password_here/$DB_PASSWORD/g" /var/www/html/wp-config.php
    sed -i "s/localhost/$DB_HOST/g" /var/www/html/wp-config.php
    
    # Adiciona chaves de segurança únicas para a instalação
    curl -s https://api.wordpress.org/secret-key/1.1/salt/ >> /var/www/html/wp-config.php
    echo "✅ WordPress instalado e configurado."
else
    echo "✅ Instalação existente do WordPress encontrada no EFS. Pulando a instalação."
fi

# [5/6] Habilitar o Apache para iniciar com o sistema
echo "[5/6] 🔥 Configurando e reiniciando o Apache..."
systemctl enable apache2
systemctl restart apache2
echo "✅ Apache configurado e reiniciado."

echo "[6/6] ✨ Script finalizado! A aplicação deve estar acessível."
echo "========================================================"
```

---

# Projeto de Infraestrutura Web Escalável na AWS com WordPress

Este repositório documenta a criação de uma infraestrutura de alta disponibilidade, escalável e resiliente na AWS para hospedar uma aplicação WordPress. O objetivo é demonstrar o uso de serviços gerenciados da AWS para construir uma arquitetura robusta, segura e automatizada.

## 1. Tecnologias Utilizadas

- **AWS (Amazon Web Services)**: Plataforma de nuvem utilizada para provisionar todos os recursos.

- **VPC (Virtual Private Cloud)**: Criação de uma rede isolada na nuvem para garantir a segurança e organização dos recursos.

- **EC2 (Elastic Compute Cloud)**: Servidores virtuais (instâncias) para executar a aplicação web (Apache + PHP).

- **RDS (Relational Database Service)**: Banco de dados MySQL gerenciado, garantindo alta disponibilidade, backups e segurança.

- **EFS (Elastic File System)**: Sistema de arquivos compartilhado e gerenciado para armazenar os arquivos do WordPress (uploads, temas, plugins), garantindo que todas as instâncias EC2 acessem os mesmos dados.

- **Application Load Balancer (ALB)**: Distribui o tráfego de entrada entre as múltiplas instâncias EC2, garantindo balanceamento de carga e alta disponibilidade.

- **Auto Scaling Group (ASG)**: Automatiza o provisionamento e o desligamento de instâncias EC2 com base na demanda (ex: uso de CPU), garantindo escalabilidade e economia de custos.

- **Ubuntu 22.04 LTS**: Sistema operacional utilizado nas instâncias EC2.

- **WordPress**: O sistema de gerenciamento de conteúdo (CMS) que a infraestrutura hospeda.

- **Apache**: Servidor web responsável por servir os arquivos do WordPress.

- **PHP**: Linguagem de programação na qual o WordPress é executado.

--------------------------------------------------------------------------------

## 2. Arquitetura da Solução

A arquitetura foi projetada para ser segura e altamente disponível, separando os recursos em sub-redes públicas e privadas.


- **VPC**: Contém todos os outros recursos de rede.

- **Sub-redes Públicas**: Hospedam o Application Load Balancer, que é o ponto de entrada para o tráfego da internet.

- **Sub-redes Privadas**: Hospedam as instâncias EC2, o banco de dados RDS e os pontos de montagem do EFS. Nenhum desses recursos é diretamente acessível pela internet, aumentando a segurança.

- **Internet Gateway (IGW)**: Permite a comunicação entre a VPC e a internet.

- **NAT Gateway**: Permite que as instâncias nas sub-redes privadas acessem a internet para atualizações de software (via `apt update`), mas impede que a internet inicie conexões com elas.

- **Fluxo de Tráfego**:
  1. O usuário acessa o site através do DNS do Load Balancer.

  2. O Load Balancer recebe a requisição na porta 80 (HTTP) e a encaminha para uma das instâncias EC2 saudáveis em uma sub-rede privada.

  3. A instância EC2 processa a requisição, se comunica com o banco de dados RDS (para dados de posts, usuários, etc.) e com o EFS (para arquivos de mídia, temas, etc.).

  4. A resposta é enviada de volta pelo mesmo caminho.

--------------------------------------------------------------------------------

## 3. Passo a Passo da Implementação

A ordem de criação dos recursos é crucial para o sucesso do projeto.

#### Passo 1: Criação da Rede (VPC)

1.  Acesse o serviço **VPC** e clique em **"Create VPC"**.
2.  Selecione a opção **"VPC and more"**.
3.  Configure com **2 Zonas de Disponibilidade**, **2 sub-redes públicas** e **2 sub-redes privadas**.
4.  Selecione **1 NAT Gateway** para permitir o acesso à internet a partir das sub-redes privadas.
5.  Criar VPC

--------------------------------------------------------------------------------

#### Passo 2: Configuração dos Security Groups (Firewalls)
Security Groups atuam como firewalls virtuais. Foram criados 4 grupos:

1.  `sg-loadbalancer`: Permite tráfego HTTP (porta 80) de qualquer lugar (`0.0.0.0/0`).
2.  `sg-ec2`: Permite tráfego HTTP (porta 80) **apenas** do `sg-loadbalancer`.
3.  `sg-rds`: Permite tráfego MySQL (porta 3306) **apenas** do `sg-ec2`.
4.  `sg-efs`: Permite tráfego NFS (porta 2049) **apenas** do `sg-ec2`.
5    Para regra de saida pode deixar todo trafego para todos os SG

--------------------------------------------------------------------------------

#### Passo 3: Criação do Banco de Dados (RDS)
1.  Acesse o serviço **RDS** e crie um novo banco de dados MySQL no *Free Tier*.
2.  Associe o banco à VPC e às sub-redes privadas criadas.
3.  Defina o acesso público como **"No"**.
4.  Associe o Security Group `sg-rds`.
5.  Crie o banco de dados
6.  Anote o **Endpoint**, o **nome de usuário** e a **senha**.

--------------------------------------------------------------------------------

#### Passo 4: Criação do Sistema de Arquivos (EFS)
1.  Acesse o serviço **EFS** e crie um novo sistema de arquivos.
2.  Associe o EFS à VPC criada.
3.  Nos "Mount Targets" (pontos de montagem), associe o Security Group `sg-efs` a cada sub-rede privada.
4.  Anote o **File system ID**(algo como fs-XXXXXXXXXX).

--------------------------------------------------------------------------------

#### Passo 5: Criação do Launch Template para EC2
Este é o "molde" para as nossas instâncias.
1.  Acesse **EC2 > Launch Templates**.
2.  Crie um novo template com a imagem do **Ubuntu Server 22.04 LTS** e tipo de instância `t2.micro`.
3.  Associe um par de chaves (Key Pair) para acesso SSH, se necessário ou crie um novo par de chaves
4.  Nas configurações de rede, **não selecione uma sub-rede** (isso será definido pelo Auto Scaling Group), mas associe o Security Group `sg-ec2`.
5.  Em "Advanced details", cole o **script `user-data`** (disponível no início deste documento), preenchendo as variáveis com os dados do seu RDS e EFS.

--------------------------------------------------------------------------------

#### Passo 6: Criação do Application Load Balancer (ALB) e Auto Scaling Group (ASG)
1.  Primeiro, crie um **Target Group** (`tg-wordpress`) para as instâncias, na VPC criada, usando o protocolo HTTP na porta 80.
2.  Em seguida, crie o **Application Load Balancer**, associando-o às **sub-redes públicas** e ao Security Group `sg-loadbalancer`. Crie um "listener" na porta 80 que encaminhe o tráfego para o `tg-wordpress`.
3.  Por fim, crie o **Auto Scaling Group**:
    *   Associe o **Launch Template** criado no passo 5.
    *   Selecione a VPC e as **duas sub-redes privadas**.
    *   Na seção de Load Balancing, anexe-o ao `tg-wordpress`.
    *   Defina a capacidade desejada (ex: 2), mínima (ex: 1) e máxima (ex: 4).
    *   O ASG irá lançar as instâncias automaticamente.

--------------------------------------------------------------------------------    

#### Passo 7: Teste Final
1.  Acesse **EC2 > Load Balancers**, selecione o seu ALB e copie o **DNS Name**.
2.  Cole o DNS no navegador. A tela de instalação do WordPress deve aparecer.
3.  Complete a instalação do WordPress. O site estará funcionando e será servido pela infraestrutura escalável.

--------------------------------------------------------------------------------

## 4. Pontos Comuns de Erro e Soluções

Durante a implementação, alguns problemas podem ocorrer. Aqui estão os mais comuns e como resolvê-los:

1.  **Problema: A página não carrega (timeout).**
    *   **Causa Provável:** Configuração incorreta dos Security Groups ou das Route Tables.
    *   **Solução:** Verifique se as regras dos Security Groups estão corretas (LB permite tráfego da internet, EC2 permite do LB, etc.). Verifique se o Load Balancer está nas sub-redes públicas e as instâncias nas privadas.

2.  **Problema: A página padrão do Apache ("It works!") é exibida em vez do WordPress.**
    *   **Causa Provável:** O script `user-data` falhou ou não executou a parte de instalação do WordPress.
    *   **Solução:** Conecte-se a uma das instâncias via SSH e verifique o log de instalação em `/var/log/wordpress-install.log`. Erros comuns incluem: EFS não montando, falha ao baixar o WordPress (problema no NAT Gateway) ou erro de sintaxe no script.

3.  **Problema: Página de "Erro ao estabelecer uma conexão com o banco de dados" do WordPress.**
    *   **Causa Provável:** As instâncias EC2 não conseguem se comunicar com o RDS.
    *   **Solução:**
        *   Verifique se o `sg-rds` permite tráfego na porta 3306 vindo do `sg-ec2`.
        *   Confirme se o endpoint do banco, nome do banco, usuário e senha no `wp-config.php` (gerado pelo `user-data`) estão 100% corretos.

4.  **Problema: Instâncias EC2 no Auto Scaling Group são terminadas logo após serem criadas.**
    *   **Causa Provável:** As instâncias não estão passando nas verificações de saúde (Health Checks) do Load Balancer.
    *   **Solução:** Geralmente, isso acontece porque o servidor web (Apache) não está rodando ou o script `user-data` falhou. Verifique o log `/var/log/wordpress-install.log` em uma instância recém-lançada (se conseguir acessá-la a tempo) para diagnosticar.

--------------------------------------------------------------------------------

## 5. Conclusão do Projeto

Este projeto demonstrou com sucesso a implementação de uma arquitetura de nuvem moderna e robusta. Ao desacoplar os componentes da aplicação (web server, banco de dados e arquivos) em serviços gerenciados distintos (EC2, RDS, EFS), alcançamos um alto nível de segurança, escalabilidade e resiliência. A automação, através do `user-data` e do Auto Scaling Group, garante que a aplicação possa se adaptar dinamicamente à demanda sem intervenção manual, otimizando custos e mantendo a performance.

--------------------------------------------------------------------------------

## 6. Considerações Finais

A infraestrutura implementada é uma base sólida que pode ser expandida com recursos adicionais, como:
- **HTTPS**: Adicionar um certificado SSL/TLS ao Load Balancer usando o AWS Certificate Manager (ACM) para garantir a comunicação criptografada.
- **CI/CD**: Implementar um pipeline de integração e entrega contínua (ex: AWS CodePipeline) para automatizar o deploy de novas versões do código.
- **Monitoramento e Alertas**: Configurar o Amazon CloudWatch para monitorar métricas de performance e criar alarmes para notificar sobre problemas.
- **Otimização de Custos**: Utilizar instâncias Spot no Auto Scaling Group para cargas de trabalho não críticas e agendar o desligamento de recursos em horários de baixa utilização.
