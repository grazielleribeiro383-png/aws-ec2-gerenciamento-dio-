# aws-ec2-gerenciamento-dio-

Documento do Desafio



Desafio DIO: Gerenciamento de Instâncias EC2 na AWS



Este repositório documenta a prática de gerenciamento de instâncias EC2 na AWS, como parte do desafio de projeto da DIO.



&nbsp;Objetivo

O objetivo deste desafio foi aplicar os conhecimentos sobre o ciclo de vida e gerenciamento básico de instâncias EC2 (Elastic Compute Cloud) na Amazon Web Services, utilizando Git e GitHub para o versionamento e entrega da documentação.



---

Prática de Gerenciamento EC2



&nbsp;1. O que é EC2? Amazon EC2 (Elastic Compute Cloud) é um serviço da AWS (Amazon Web Servics) que permite criar e gerenciar máquinas virtuais na nuvem. ssas máquinas são chamadas de \*\*instâncias\*\* e funcionam como servidores que pdem rodar aplicações, sites ou sistemas, sem precisar de um computador físico.

2\. Como criar (Launch) uma instância?

O processo de criação (launch) de uma instância EC2 seguiu estas etapas:



1\.  Acesse o console da AWS → EC2 → Launch instance.

2\.  \*\*Escolha uma AMI (Amazon Machine Image)\*\* — o sistema operacional da instância.

3\.  \*\*Selecione o tipo de instância\*\* (ex: `t2.micro` – gratuita).

4\.  Configure detalhes da instância (rede, storage, tags).

5\.  \*\*Crie ou selecione um par de chaves (Key Pair)\*\* para acessar via SSH.

6\.  \*\*Escolha ou crie um Security Group\*\* (grupo de segurança).

7\.  Clique em `Launch Instance` para iniciar a máquina virtual.



\### 3. O que é uma AMI (Amazon Machine Image)?

Uma AMI é uma imagem do sistema operacional usada para criar instâncias EC2. Ela contém o sistema base e as configurações iniciais necessárias para rodar o servidor.



\* \*\*AMI usada na prática:\*\* Amazon Linux 2 (ou pode ser Ubuntu, Windows, etc.).



\### 4. O que é um Security Group?

Um Security Group funciona como um \*\*firewall virtual\*\* que controla o tráfego de entrada e saída da instância EC2. Ao criar a instância, definimos quais portas (protocolos) estarão abertas.



\* \*\*Exemplo de regras usadas:\*\*

&nbsp;   \* \*\*Porta 22 (SSH):\*\* Para acessar o servidor via terminal.

&nbsp;   \* \*\*Porta 80 (HTTP):\*\* Para sites/aplicações web (se necessário).



\### 5. Diferença entre Parar (Stop) e Encerrar (Terminate)



\* \*\*Stop (Parar):\*\*

&nbsp;   \* A instância é desligada, mas pode ser iniciada novamente.

&nbsp;   \* O volume (disco) é mantido.

&nbsp;   \* Cobrança é pausada pelo uso da instância, mas o armazenamento (EBS) continua sendo cobrado.



\* \*\*Terminate (Encerrar):\*\*

&nbsp;   \* A instância é \*\*excluída permanentemente\*\*.

&nbsp;   \* O disco (EBS) e todos os dados são apagados.

&nbsp;   \* Não é possível reiniciar a instância depois.



---



\## 🛠️ Ferramentas e Conceitos de Versionamento (Git/GitHub)



Para a entrega deste desafio, utilizei Git e GitHub.



\* \*\*Git:\*\* Um sistema de controle de versão distribuído, gratuito e de código aberto. É uma ferramenta de software usada para rastrear alterações no código e colaborar.

\* \*\*GitHub:\*\* Uma plataforma centralizada para hospedagem e gerenciamento de código usando Git.

\* \*\*Controle de Versão:\*\* Um sistema que rastreia alterações no código do software ao longo do tempo.

\* \*\*Repositório:\*\* O local de armazenamento centralizado para todos os arquivos e versões do projeto.

\* \*\*Clone (`git clone`):\*\* O comando usado para criar uma cópia local de um repositório a partir de um servidor remoto.

\* \*\*Commit (`git commit`):\*\* O ato de salvar alterações localmente no repositório.

\* \*\*Push (`git push`):\*\* O ato de enviar as alterações locais (commits) para o servidor remoto (GitHub).

