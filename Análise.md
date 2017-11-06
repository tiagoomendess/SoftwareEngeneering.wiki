[< Voltar](https://github.com/tiagoomendess/SoftwareEngeneering/wiki/Home)
# **Análise**

A análise é uma fase muito importante no ciclo de de vida de um projeto, seja ele de software ou não. É nesta faze que ...
### Contexto

Desta forma, iremos realizar um projeto direcionado para a uma Câmara Municipal, que irá criar uma interface adicional de comunicação entre o Município e os seus utilizadores de serviços, como por exemplo o abastecimento de água.

### Descrição do Problema

A autarquia pretende implementar um quiosque na sua área de atendimento aos cidadãos, para que estes possam realizar algumas tarefas de forma autónoma sem a necessidade do atendimento de um colaborador.

### Stakeholders

Os intervenientes neste projeto serão:
* Câmara Municipal
* Cidadãos Munícipes
* Analistas do Projeto

### Objetivos de Negócio e Benefícios

O Principal objetivo deste projeto é disponibilizar uma nova forma de interacção entre os cidadãos e os serviços que estes utilizam, providenciando ao cidadão uma alternativa às filas de espera, e diminuindo os custos da instituição governamental tanto a nível de recursos humanos como de manutenção da via pública.

## **Âmbito da aplicação da solução de software**

### Funções do sistema:
* Gestão dos serviços de água 
* Registo de avarias do Saneamento
* Manutenção das áreas publicas

### Objectivos do sistema :
O sistema irá permitir que qualquer cidadão consulte o seu serviço de água, registe avarias detectadas no saneamento e comunique problemas nos espaços públicos.
* Melhorar a comunicação entre autarquia e munícipes 
* Facilitar a gestão individual do cidadão 

### Lista de features do sistema:
* Gestão de serviço de água: futuras anteriores, leitura do consumo, registo de avarias
* Registo de avarias do saneamento
* Manutenção das áreas publicas: comunicar problemas em espaços públicos como por exemplo buracos na estrada, avarias na eliminação. 

## **Requisitos Funcionais**

| ID | TAG | Requisito | Descrição | MOSCOW |
|----|-----|-----------|-----------|--------|
|RF01| Acesso ao Sistema | Ecrã de login de acesso | O sistema tem de possuir ecrã de login que impeça a utilização por parte de agentes não autorizados, só munícipes poderão utilizar a plataforma. | Must
|RF02 | Acesso ao sistema | Registo de Munícipe | O sistema tem de possuir um ecrã de pedido de registo de cidadãos, para que posteriormente, após aprovação da administração, tenha acesso ao sistema, sendo enviado por carta para o seu domicílio as credenciais de acesso. O Registo deverá conter Nome do cidadão, Data de nascimento, Morada e Numero de Contribuinte| Must |
| RF03 | Acesso ao sistema | Reposição da palavra passe | A aplicação tem de permitir realizar a reposição da palavra passe do cidadão em caso de esquecimento ou erro na palavra-passe. | MUST |
| RF04 | Água | Consultar Faturas antigas | O sistema deve permitir consultar as faturas antigas, de meses e anos transatos. | Must |
| RF05 | Água | Comunicar Consumo | O sistema deve permitir comunicar a leitura do consumo de água do respetivo período. | Must |
| RF06 | Água | Registar Avarias | O sistema deve permitir que se consiga registar avarias que tenham sido detetadas. | Must |
| RF07 | Saneamento | Registar Avarias | O sistema deve permitir que se consiga registar avarias detetadas no saneamento. | Must |
| RF08 | Manutenção de Áreas Públicas | Comunicação de Problemas | O sistema deve permitir que possam ser comunicadas problemas que tenham sido detetados nos espaços públicos, como por exemplo buracos na via publica ou avarias na iluminação etc | Must |
| RF09 | Manutenção de Áreas Públicas | Carregar Imagens | O sistema deve permitir que sejam incluídas/inseridas imagens que mostrem avarias ou problemas detetados nos espaços públicos. | Must |
| RF10 | Serviço Web | Aplicação WEB | A aplicação deverá estar preparada para integrar com o sistema de faturação da Câmara Municipal para que seja possível consultar os dados de faturação. | Should |
| RF11 | Serviço Web | Controlo de Acessos | Deverá ser possível a autenticação pelas contas da Google e do Facebook, depois de validado o acesso ao cidadão. | Should |
| RF12 | Serviço Web | Web Services | A aplicação deverá estar preparada com um web service que permite registar leituras da agua. A ideia é ter um formulário no website do municipio que faz uso desse mesmo web service | Must |



## **Requisitos Não Funcionais** 

| ID | Requisito | Descrição | MOSCOW |
|----|-----------|-----------|--------|
| RFN01 | Interface Simples | Devido ao grande público-alvo, a plataforma deve ser simples, com uma interface intuitiva para que seja acessível a toda população. | MUST |
| RNF02 | Integração | A plataforma deverá estar preparada para comunicação externas de web services para autenticação | Must |
| RNF03 | Segurança e Privacidade | A natureza das informações tratadas na aplicação são sensíveis e pessoais, dai a aplicação deve ter vários procedimentos de segurança | Must |
| RNF04 | Desempenho | A plataforma mesmo sendo uma plataforma web, deve ser rápida no envio de transação de informações com o servidor | Must |
| RNF05 | Acesso a Dados | A plataforma deverá ter acesso a dados do município para que estes sejam apresentados ao utilizador | Must |
| RNF06 | Caso de Falha | A plataforma deve estar preparada com um sistema de log onde regista todas operações e a certificar se que todas as operações feitas pela rede seja feita com sucesso | Should |
| RNF07 | Arquitetura | Deve ser implementada uma programação por camadas para garantir melhor organização de código e maior segurança | Should |
| RNF08 | Atualizações | A plataforma será atualizada ao logo do tempo mesmo apos a sua implementação | Could |








