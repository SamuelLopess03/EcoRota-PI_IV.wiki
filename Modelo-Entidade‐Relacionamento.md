<img width="731" height="382" alt="Modelo ER PI4 drawio" src="https://github.com/user-attachments/assets/66887dbe-71c2-44fe-9798-d3ec2af55c09" />

## Entidades e Atributos

### ADMINISTRADOR
Usuários internos do sistema com permissões de gestão.
* email (único, not null)
* senha_hash (armazenado com bcrypt - RNF03)

### BAIRRO
Áreas geográficas de Crateús para organização das rotas.
* id_bairro (ou nome)

### ROTA
Definição das rotas de coleta percorridas pela RECICRATIU.

* id_rota (ou nome)
* (horario_inicio)
* (horario_fim)
* dia

### ROTA_BAIRRO
Tabela associativa para relacionamento N:M entre rotas e bairros.
* id_rota 
* id_bairro 

### PONTO_DE_COLETA
Ecopontos.

* id_ponto
* id_bairro
* endereço
* tipo (enum: 'fixo', 'parceiro')
* status (enum: 'ativo', 'inativo')

### COLETA
* status (enum: 'realizada', 'pendente', 'cancelada')

### NOTIFICAÇÃO
Lembretes por email cadastrados pelos usuários.

* id_notificacao 
* id_rota
* email_destino
* status (enum: 'pendente', 'enviado', 'falhou')

### FEEDBACK
Avaliações da coleta realizada.

* id_feedback
* comentário
* bairro
* data
* tipo de problema (enum)


***
## Explicações dos Relacionamentos Principais

* **ROTA ↔ BAIRRO (N:M):** Uma rota pode atender múltiplos bairros e um bairro pode ser atendido por várias rotas em dias diferentes. Implementado via tabela associativa ROTA_BAIRRO.
* **COLETA → FEEDBACK (1:N):** Cada evento de coleta pode gerar múltiplos relatos de problemas ou avaliações, permitindo acompanhamento da qualidade do serviço.
* **ADMINISTRADOR → ROTA/PONTO_DE_COLETA (1:N):** Administradores têm permissão para cadastrar e gerenciar rotas e pontos de coleta, garantindo controle de acesso.