<img width="731" height="382" alt="Modelo ER PI4 drawio" src="https://github.com/user-attachments/assets/66887dbe-71c2-44fe-9798-d3ec2af55c09" />

## Modelo Conceitual do Projeto

### 1. Entidades Conceituais
#### 1.1 Administrador
Representa o gestor autenticado responsável pelas operações do sistema.

**Responsabilidades:**
- Gerenciar rotas de coleta
- Gerenciar ecopontos
- Gerenciar assinantes de notificações
- Visualizar e atualizar problemas reportados
- Autenticar-se no sistema

#### 1.2 Rota de Coleta
Define uma rota de coleta associada a um conjunto de bairros.

**Responsabilidades:**
- Registrar dias e horários da coleta
- Associar bairros atendidos
- Ser consultada por cidadãos por meio de localização

#### 1.3 Ecoponto
Ponto físico para descarte voluntário de materiais recicláveis.

**Responsabilidades:**
- Registrar endereço e coordenadas
- Definir materiais aceitos
- Definir horários de funcionamento
- Ser consultado e filtrado pelos cidadãos

#### 1.4 Assinante de Notificação
Representa um cidadão que deseja receber alertas de coleta via e-mail.

**Responsabilidades:**
- Registrar e-mail e endereço
- Receber lembretes automáticos com base na rota
- Ser administrado (ativado/desativado) pelo gestor

#### 1.5 Problema Reportado
Relato feito por um cidadão sobre falhas no serviço de coleta.

**Responsabilidades:**
- Registrar endereço, data, tipo do problema e anexos
- Gerar protocolo único
- Ser atualizado pelo administrador quanto ao status
- Permitir filtros por bairro, data e tipo

#### 1.6 Bairro
Unidade geográfica utilizada para organizar rotas, ecopontos e relatos.

**Responsabilidades:**
- Classificar rotas por região
- Auxiliar na localização quando a geolocalização falhar
- Servir como ponto de referência para filtros e relatórios

### 2. Relacionamentos Conceituais
- Administrador → gerencia → Rota: O administrador cria, edita e remove rotas.
- Administrador → gerencia → Ecoponto: Inclui inserção, edição e remoção.
- Administrador → gerencia → Assinante: Pode ativar, desativar ou remover assinantes.
- Administrador → gerencia → Problema Reportado: Consulta, filtra e atualiza o status dos relatos.
- Rota → atende → Bairros: Uma rota cobre um conjunto de bairros.
- Assinante → vinculado à → Rota: O assinante recebe alertas da rota correspondente ao seu endereço.
- Problema Reportado → ocorre em → Bairro: Cada problema está associado a um bairro.
- Ecoponto → localizado em → Bairro: Cada ecoponto pertence a um bairro.