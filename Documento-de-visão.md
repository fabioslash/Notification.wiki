**Documento de Visão**


**I. Objetivo deste Documento**

Este documento apresenta as principais características e lista os requisitos de alto-nível do sistema Inspetor Público. Estas informações foram acordadas entre os principais patrocinadores do projeto e assume-se que serão de conhecimento de qualquer participante do mesmo.


**II. Características do Sistema**

O sistema Inspetor Público tem o propósito de ser um canal de comunicação entre os orgãos municipais e os cidadãos. Fornecendo uma ferramenta para avaliação dos feitos realizados pela administração pública. O cidadão terá um aplicativo no sistema Android onde poderá verificar os feitos realizados pela administração pública e avaliar através de um nível de excelência já pré cadastrado (RUIM, REGULAR, BOM, MUITO BOM, EXCELENTE) e receber feedbacks por mensagens PUSH da administração pública. A administração pública terá um sistema na plataforma WEB que irá cadastrar os eventos, cadastrar os usuários por níveis hierárquicos. Na plataforma WEB que é de uso exclusivo da administração pública, terá a funcionalidade de ver as notas que os cidadãos deram para cada evento cadastrado.


**II.a) Interações e Integrações**

Sistema na plataforma WEB
Sistema Mobile na plataforma Android


**II.b) Funcionalidades**

- Website de uso exclusivo da administração pública.

Cadastrar cidadãos por níveis hierárquicos.

Cadastrar eventos realizados pela administração pública.

Verificar as notas dadas pelos cidadãos para cada evento cadastrado.

Enviar mensagens PUSH para o aplicativo mobile, filtrando para apenas os cidadãos que deram notas para o evento.


- App no sistema Android, de uso exclusivo do cidadão.

Realizar a autenticação através do email.

Ver a lista de eventos cadastrados pela administração pública.

Dar notas através dos níveis de excelência já pré cadastrados(RUIM, REGULAR, BOM, MUITO BOM, EXCELENTE)

Receber os feedbacks por mensagens PUSH da administração pública relacionadas aos eventos que foi dado nota.

Ver os feedbacks já recebidos.


**II.c) Restrições do Produto**

O desenvolvimento do sistema Notificação, está sujeito a disponibilidade dos desenvolvedores, no qual apenas poderão trabalhar no projeto nos finais de semana.

O tempo de resposta do envio e do recebimento da notificação, está sujeito a velocidade da internet e do cliente

O app mobile Inspetor Público está sujeito a ter a versão inicial apenas para o sistema Android


**II.d) Premissas do Produto**

Disponibilidade do servidor GCM


**III. Usuários do Sistema**

As empresas alvos do sistema do Inspetor Público, são as administrações públicas que desejam ter uma plataforma para obter a opinião dos eventos que estão sendo realizados por eles. Os cidadãos que desejam dar notas para os eventos da administração pública e desejam receber feedbacks sobre o andamento dos eventos ou motivos de qualquer efeito inesperado.

**III.a) Caracterização dos Usuários**

Administração pública que  deseja manter o cidadão informado dos motivos e sobre andamentos de eventos que a mesma está realizando ou que foi realizado.

Cidadãos que desejam dar notas para os eventos da administração pública e que desejam ser informados dos motivos da falha ou do sucesso dos eventos da administração pública.


**III.b) Utilização do Sistema**

A administração pública irá  inserir os cidadãos com níveis hierárquicos e suas características: nome, email, senha. Onde o email será usado para autenticação. A administração pública irá cadastrar os eventos que está realizando. Os eventos contará com um número de protocolo, nome, descrição do feito e a nota recebidas.
O cidadão na aplicação terá que se autenticar pelo seu email e chave. Ver os eventos que poderá dar as notas, depois de dar a nota, ele estará apto a receber os feedbacks da administração pública dos eventos que foi dado nota. Terá uma tela onde poderá ver o histórico de feedbacks já recebidos.


**III.c) Mercado Alvo**

O público alvo do sistema são órgão público em geral, pois são muito os consumidores final, vai ser oferecido serviços de interesse popular. O concorrente principal é serviço de SMS das operadoras de telefonia. A forma para se ganhar dinheiro série através de propaganda, que grande empresas que tem seus emteresses volta ao órgão público. Ex construtoras, empresas de alimenta para merenda escolar.


**IV. Características do Projeto**


**IV.a) Recursos Necessários**

Desenvolvedores de JAVA na plataforma Android.
Desenvolvedores de JAVA para o backend.
Desenvolvedores para o FrontEnd
Conta ativa na plataforma do Google Developers Console


**IV.b) Custo e Cronograma**

Será apontando para um documento no GitHub

