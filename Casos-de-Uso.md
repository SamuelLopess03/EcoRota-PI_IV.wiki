Este documento reúne todos os casos de uso do sistema **EcoRota**, responsável por auxiliar na comunicação, consulta e gestão das ações de coleta seletiva da RECICRATIU.

# 🗂️ Sumário
- [CU01 – Consultar Rota e Dia da Coleta](#cu01--consultar-rota-e-dia-da-coleta)
- [CU02 – Cadastrar Notificações por E-mail](#cu02--cadastrar-notificações-por-e-mail)
- [CU03 – Relatar Problema na Coleta](#cu03--relatar-problema-na-coleta)
- [CU04 – Cadastrar Rota](#cu04--cadastrar-rota)
- [CU05 – Cadastrar Ponto de Coleta Externo](#cu05--cadastrar-ponto-de-coleta-externo)
- [CU06 – Consultar Ecopontos](#cu06--consultar-ecopontos)
- [CU07 – Visualizar Informações Institucionais](#cu07--visualizar-informações-institucionais)
- [CU08 – Administrar Assinantes de Notificações](#cu08--administrar-assinantes-de-notificações)
- [CU09 – Gerenciar Problemas Reportados](#cu09--gerenciar-problemas-reportados)
- [CU10 – Autenticar Administrador](#cu10--autenticar-administrador)
- [CU11 – Editar ou Remover Rota Existente](#cu11--editar-ou-remover-rota-existente)
- [CU12 – Editar ou Remover Ecoponto](#cu12--editar-ou-remover-ecoponto)
- [Visualização dos Diagramas de Casos de Uso](#visualizacao-dos-diagramas-de-casos-de-uso)

### **CU01 – Consultar Rota e Dia da Coleta**

**Ator:** Usuário Visitante  
**Pré-condição:** O usuário acessou a homepage do sistema e o mapa de rotas está carregado

**Fluxo Principal:**

1. O navegador fornece a localização do usuário.
2. O sistema localiza o endereço no banco de rotas.
3. O sistema exibe o dia e horário da coleta para aquele endereço.
4. O sistema destaca a rota correspondente no mapa interativo.

**Fluxo Alternativo 1 (Endereço não encontrado):**

- Se o endereço não for localizado:
  - O sistema exibe a mensagem: **"Endereço não encontrado. Verifique a sua localização."**

**Fluxo Alternativo 2 (Usuário insere a localização manualmente):**

- Caso o usuário não utilize a localização automática:
  - O sistema solicita que ele insira manualmente a sua localização (bairro ou endereço aproximado).

**Fluxo de Exceção (Sistema indisponível):**

- Se o serviço de geolocalização falhar:
  - O sistema exibe mensagem de erro e sugere consulta manual via lista de bairros.

**Pós-condição:**  
O usuário visualiza dia, horário e rota de coleta para o seu endereço.

---

### **CU02 – Cadastrar Notificações por E-mail**

**Ator:** Usuário Visitante  
**Pré-condição:** O usuário informa um e-mail válido

**Fluxo Principal:**

1. O usuário informa o endereço de coleta.
2. O usuário ativa o lembrete inserindo seu e-mail.
3. O sistema valida o e-mail e envia uma mensagem de teste confirmando o cadastro.

**Fluxo de Exceção (E-mail inválido):**

- Se o e-mail rejeitar o envio:
  - O sistema notifica o usuário e suspende o cadastro dos lembretes.

**Pós-condição:**  
O usuário é registrado para receber alertas de coleta.

---

### **CU03 – Relatar Problema na Coleta**

**Ator:** Usuário Visitante  
**Pré-condição:** A coleta referida deve ter ocorrido nas últimas 72 horas

**Fluxo Principal:**

1. O usuário acessa a opção **"Reportar Problema"**.
2. O usuário informa CEP, data da coleta e tipo de problema.
3. O sistema registra a ocorrência, gera protocolo e envia confirmação por e-mail.

**Fluxo Alternativo 1 (Falta de informação):**

- Se o usuário não souber o CEP exato:
  - O sistema permite busca por bairro ou endereço aproximado.

**Fluxo de Exceção (Anexo muito grande):**

- Se um anexo exceder 5MB:
  - O sistema exibe alerta informando a limitação (opção de compressão pode ser oferecida futuramente).

**Pós-condição:**  
Um protocolo de atendimento é gerado e vinculado ao relato.

---

### **CU04 – Cadastrar Rota**

**Ator:** Administrador  
**Pré-condição:** O administrador está autenticado e possui permissão de cadastro

**Fluxo Principal:**

1. O administrador acessa o módulo **"Cadastro de Rota"**.
2. Seleciona os bairros/endereços atendidos e define dia(s) e horário(s) de coleta.
3. O administrador salva o cadastro.
4. O sistema publica a rota no mapa.

**Pós-condição:**  
A nova rota torna-se disponível para consulta pelos usuários.

---

### **CU05 – Cadastrar Ecoponto**

**Ator:** Administrador  
**Pré-condição:** O administrador está autenticado e possui permissão de cadastro

**Fluxo Principal:**

1. O administrador acessa o módulo **"Ecopontos"**.
2. Insere endereço completo e coordenadas geográficas.
3. Define horários de funcionamento e materiais aceitos.
4. Salva as informações.
5. O sistema publica o ecoponto no mapa.

**Pós-condição:**  
O ecoponto fica disponível para consulta pública.

---

### **CU06 – Consultar Ecopontos**

**Ator:** Usuário Visitante  
**Pré-condição:** O mapa de ecopontos está carregado

**Fluxo Principal:**

1. O usuário acessa a seção **"Ecopontos"**.
2. O sistema exibe o mapa com todos os ecopontos cadastrados.
3. O usuário seleciona um ponto no mapa.
4. O sistema apresenta detalhes: endereço, materiais aceitos e horários.
5. O usuário pode traçar rota até o ecoponto (opcional via geolocalização).

**Fluxo Alternativo 1 (Filtragem):**

- Se o usuário aplica filtros como “baterias”, “vidro”, “plástico”:
  - O sistema exibe apenas os ecopontos correspondentes.

**Fluxo de Exceção (Mapa indisponível):**

- O sistema exibe: **"Mapa temporariamente indisponível. Tente novamente mais tarde."**

**Pós-condição:**  
O usuário obtém informações sobre ecopontos próximos.

---

### **CU07 – Visualizar Informações Institucionais**

**Ator:** Usuário Visitante  
**Pré-condição:** O sistema deve estar funcionando corretamente

**Fluxo Principal:**

1. O usuário acessa a página **"Sobre a RECICRATIU"**.
2. O sistema exibe missão, visão, valores e histórico.
3. O usuário pode navegar por abas como “Projetos”, “Equipe” ou “Impacto Ambiental”.

**Pós-condição:**  
O usuário obtém informações oficiais da instituição.

---

### **CU08 – Administrar Assinantes de Notificações**

**Ator:** Administrador  
**Pré-condição:** Administrador autenticado no sistema

**Fluxo Principal:**

1. O administrador acessa o módulo **"Notificações"**.
2. O sistema lista todos os e-mails cadastrados (com filtros).
3. O administrador ativa, desativa ou remove assinantes.
4. O sistema salva as alterações.

**Fluxo Alternativo (E-mail inexistente):**

- Se o administrador tentar alterar um e-mail que não existe:
  - O sistema exibe: **"Assinante não encontrado."**

**Pós-condição:**  
A lista de assinantes permanece atualizada e organizada.

---

### **CU09 – Gerenciar Problemas Reportados**

**Ator:** Administrador  
**Pré-condição:** Administrador autenticado  
**Regra de Negócio:** Apenas relatórios dos últimos 30 dias são exibidos

**Fluxo Principal:**

1. O administrador acessa o módulo **"Problemas Reportados"**.
2. O sistema lista relatos com protocolo, data e descrição.
3. O administrador seleciona um relato.
4. O sistema exibe todos os dados enviados pelo usuário (incluindo anexos).
5. O administrador marca o relato como “Resolvido”, “Em análise” ou envia resposta.
6. O sistema salva as alterações.

**Fluxo Alternativo (Filtro de dados):**

- O administrador pode filtrar por data, bairro ou tipo de problema.
- O sistema exibe apenas registros compatíveis.

**Fluxo de Exceção (Protocolo inválido):**

- O sistema exibe: **"Protocolo inválido ou expirado."**

**Pós-condição:**  
Os relatos ficam atualizados e organizados conforme status.

---

### **CU10 – Autenticar Administrador**

**Ator:** Administrador  
**Pré-condição:** O administrador possui cadastro ativo

**Fluxo Principal:**

1. O administrador acessa a página de login.
2. Informa e-mail e senha.
3. O sistema valida as credenciais.
4. O administrador é redirecionado ao painel administrativo.

**Fluxo Alternativo (Senha incorreta):**

- O sistema exibe: **"Credenciais inválidas."**

**Fluxo de Exceção (Conta bloqueada):**

- Após múltiplas tentativas:
  - O sistema bloqueia a conta.
  - O sistema envia um e-mail de aviso ao administrador.

**Pós-condição:**  
O administrador acessa o painel de controle.

---

### **CU11 – Editar ou Remover Rota Existente**

**Ator:** Administrador  
**Pré-condição:** A rota deve estar previamente cadastrada

**Fluxo Principal:**

1. O administrador acessa o módulo **"Rotas"**.
2. Seleciona a rota desejada.
3. Edita informações como bairro, dia, horário ou setor.
4. Ou remove a rota.
5. O sistema salva e atualiza o mapa.

**Fluxo de Exceção 1 (Dados inconsistentes):**

- Se houver conflito de rotas:
  - O sistema exibe: **"Conflito de rotas. Verifique os dados."**

**Fluxo de Exceção 2 (Rota vinculada a notificações):**

- Se houver usuários assinantes vinculados à rota:
  - O sistema solicita confirmação dupla antes da remoção.

**Pós-condição:**  
A rota é atualizada ou removida conforme a ação executada.

---

### **CU12 – Editar ou Remover Ecoponto**

**Ator:** Administrador  
**Pré-condição:** Ecoponto previamente cadastrado

**Fluxo Principal:**

1. O administrador acessa o módulo **"Ecopontos"**.
2. Seleciona o ecoponto desejado.
3. Edita endereço, horários ou materiais aceitos.
4. Ou remove o ecoponto.
5. O sistema salva e atualiza o mapa.

**Fluxo de Exceção (Ecoponto vinculado a notificações):**

- Se houver usuários assinantes vinculados ao ecoponto:
  - O sistema solicita confirmação dupla antes da remoção.

**Pós-condição:**  
O ecoponto é atualizado ou removido do sistema.

---

### 🔍 **Visualização dos Diagramas de Casos de Uso**

Você pode acessar os diagramas de casos de uso desenvolvidos na plataforma **Lucidchart** através do link abaixo:

🔗 [Clique aqui para visualizar os diagramas no Lucidchart](https://lucid.app/lucidchart/3db3d231-58a8-42e8-af8b-cb6758efbed8/edit?view_items=.Q4MeaXKLHhP&page=.Q4MUjXso07N&invitationId=inv_358af30b-2700-49ba-8370-73b43fff79a4)
