## ESSENCIAL
### RF01: Exibir rotas no mapa interativo - ESSENCIAL
* O sistema deve renderizar as rotas de coleta em um mapa interativo, permitindo zoom e navegação clara por bairros.

### RF02: Mostrar rota da localização do usuário - ESSENCIAL
* O sistema deve usar da localização do usuário para mostrar informações da sua rota.

### RF03: Mostrar outras rotas [ativas] - ESSENCIAL
* O sistema deve ser capaz de mostrar outras rotas além da do usuário.

### RF14: Permitir busca de rota - ESSENCIAL
* O sistema deve fornecer um campo de texto para que o usuário possa digitar um endereço e buscar manualmente as informações correspondentes.

### RF31: Gerenciamento de Rotas - ESSENCIAL
* Um dos módulos de operação do administrador deve ser o gerenciamento de rotas, no qual é possível cadastrar, editar e remover as rotas.

### RF05: Cadastrar Rota - ESSENCIAL
* O administrador deve cadastrar rotas de coleta por localização e data.

### RF11: Limpar Rota Após o Prazo - ESSENCIAL
* Após a data da rota passar, essa rota é automaticamente excluída do sistema.

### RF24: Editar Rota - ESSENCIAL
* O administrador deve ser capaz de editar uma rota (no caso de erro ou mudança).

### RF12: Remover Localizações - ESSENCIAL
* O administrador deve remover localizações inutilizadas do banco de dados.

### RF18: Exibir informações [institucionais] - ESSENCIAL
* O sistema deve possuir uma seção que exiba informações como a história da RECICRATIÚ, assim como Sobre o desenvolvimento do site.

### RF19: Autenticar administrador no sistema - ESSENCIAL
* O sistema deve fornecer uma página de login para que administradores possam acessar o painel de gerenciamento com e-mail e senha.
* Essa página de login deve possuir layout significativamente diferente da página principal para assustar o [usuário] não-administrador que for ali por acaso.

### RF27: Gerenciamento de Administradores - ESSENCIAL
* Um dos módulos de operação do administrador deve ser o gerenciamento de administradores, no qual é possível cadastrar e remover outros administradores.

### RF28: Cadastrar novo administrador - ESSENCIAL
* O administrador deve ser capaz de cadastrar um novo administrador (c/ CPF e senha predefinida).

### RF29: Primeiro Login do Novo Administrador - ESSENCIAL
* Após logar pela primeira vez (c/ CPF e senha), o sistema força o Novo Administrador a inserir o seu e-mail e a criar uma nova senha.

### RF30: Remover um administrador - ESSENCIAL
* Deve ser possível remover um administrador existente, mas é preciso cumprir alguns requisitos para evitar falhas graves.


## IMPORTANTE

### RF07: Exibir agenda de coleta - IMPORTANTE
* O sistema deve exibir um calendário mostrando todas as rotas (c/ localizações e datas) cadastradas.

### RF09: Exibir instruções de preparo - IMPORTANTE
* O sistema deve mostrar orientações específicas de como embalar os materiais antes da coleta (levando o usuário até uma cartilha do cliente).

### RF13: LEVAR AO DISQUE COLETA SELETIVA - IMPORTANTE
* Deve haver um local no site que leve o usuário até o Disque Coleta Seletiva (no Whatsapp).

### RF25: Validar consistência de rotas - IMPORTANTE
* Ao cadastrar ou editar uma rota, o sistema deve verificar se há sobreposição de horários ou duplicidade de dados com outras rotas e alertar o administrador em caso de conflito.

### RF26: Bloquear conta de administrador após falhas de login - IMPORTANTE
* O sistema deve bloquear temporariamente a conta de um administrador após um número predefinido de tentativas de login malsucedidas e notificá-lo por e-mail.


## DESEJÁVEL

### RF04: Cadastrar notificações por e-mail - DESEJÁVEL
* O sistema deve permitir que o usuário cadastre seu e-mail para receber lembretes automatizados 24h antes da coleta em seu endereço.

### RF22: Gerenciar assinantes de notificações - DESEJÁVEL
* O administrador deve ter acesso a uma lista de e-mails cadastrados para notificações, com a funcionalidade de ativar, desativar ou remover assinantes.

### RF06: Relatar problema na coleta - DESEJÁVEL
* O usuário deve ser capaz de registrar problemas (ex: coleta não realizada) informando endereço, data e tipo de ocorrência, com anexo opcional de foto.

### RF20: Gerenciar status de problemas reportados - DESEJÁVEL
* O administrador deve ser capaz de visualizar os problemas relatados pelos cidadãos e alterar seu status (ex: "Em análise", "Resolvido").

### RF21: Filtrar problemas reportados - DESEJÁVEL
* No painel administrativo, o sistema deve permitir a filtragem dos relatos de problema por critérios como data, localização, tipo de problema ou status.

### RF08: Consultar estatísticas de descarte - DESEJÁVEL
* O sistema deve exibir dados agregados sobre taxas de reciclagem por bairro, atualizadas conforme o administrador cadastra as estatísticas.

### RF23: Cadastro de estatísticas - DESEJÁVEL
* O sistema deve possuir uma seção na qual o administrador cadastra certos dados da coleta (volume, p.ex.) e o sistema monta estatística em cima disso.

### RF10: Coletar feedback - DESEJÁVEL
* O usuário deve poder avaliar a coleta e registrar comentários.

### RF15: Exibir mapa de Ecopontos - DESEJÁVEL
* O sistema deve exibir um mapa interativo com a localização de todos os Ecopontos (pontos de coleta externos) cadastrados.

### RF16: Cadastrar Ecopontos - DESEJÁVEL
* O administrador deve cadastrar a localização de cada ecoponto.

### RF26: Editar Ecopontos - DESEJÁVEL
* O administrador deve ser capaz de editar as informações de um ecoponto (em especial sua localização que é variável).

### RF17: Remover Ecoponto - DESEJÁVEL
* O administrador deve remover cada ecoponto manualmente.