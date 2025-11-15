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
- [CU11 – Editar ou Remover Rota Existente](#cu11--editar-ou-remover-rota-existente-opcional-mas-recomendado)
- [CU12 – Editar ou Remover Ecoponto](#cu12--editar-ou-remover-ecoponto-opcional-mas-recomendado)

### **CU01 – Consultar Rota e Dia da Coleta**

**Ator:** Usuário Visitante  
**Pré-condição:** O usuário acessou a homepage do sistema e o mapa de rotas está carregado  

**Fluxo Principal:**
1. O navegador fornece a localização do usuário
3. O sistema localiza o endereço no banco de rotas
4. O sistema exibe o dia da semana e horário de coleta daquele endereço
5. O sistema destaca a rota correspondente no mapa interativo

**Fluxo Alternativo 1 (Endereço não encontrado):**
- Se o endereço não for localizado
- O sistema exibe mensagem: "Endereço não encontrado. Verifique a sua localização."

**Fluxo Alternativo 2 (Usuário insere a sua localização manualmente):**
- Caso o usuário não utiliza da localização do navegador
- O sistema pede para que ele insira a sua localização manualmente (só o bairro?).

**Fluxo de Exceção (Sistema indisponível):**
- Se o serviço de geolocalização falhar
- O sistema exibe mensagem de erro e sugere consulta manual por lista de bairros

---

### **CU02 – Cadastrar Notificações por E-mail**

**Ator:** Usuário Visitante
**Pré-condição:** O usuário informa o seu e-mail

**Fluxo Principal:**
1. O usuário informa o endereço de coleta
2. O usuário ativa o lembrete (no campo que diz isso <-) inserindo seu e-mail
3. O sistema confirma e envia e-mail de teste

**Fluxo de Exceção (E-mail inválido):**
- Se o e-mail rejeitar o envio
- O sistema notifica o usuário e suspende os lembretes

---

### **CU03 – Relatar Problema na Coleta**

**Ator:** Usuário Visitante  
**Pré-condição:** A coleta deve ter ocorrido nas últimas 72h  

**Fluxo Principal:**
1. O usuário acessa a opção "Reportar Problema"
2. O usuário informa CEP, data da coleta e tipo de problema (não realizada, material não recolhido, etc.)
3. O sistema gera protocolo e envia e-mail de confirmação

**Fluxo Alternativo 1 (Falta de informação):**
- Se o usuário não souber o CEP exato
- O sistema permite busca por nome do bairro e aproximação de endereço

**Fluxo de Exceção (Anexo muito grande):**
- Se o anexo exceder 5MB
- O sistema exibe alerta (e oferece compressão automática?)

---

### **CU04 – Cadastrar Rota**

**Ator:** Administrador 
**Pré-condição:** O administrador está autenticado e possui permissão de cadastro  

**Fluxo Principal:**
1. O administrador acessa o módulo "Cadastro de Rota"
2. O administrador seleciona os endereços (apenas os bairros?) e o(s) dia(s) (horário?) daquele endereço
3. O administrador salva e o sistema publica o ponto no mapa

---

### **CU05 – Cadastrar Ecoponto**

**Ator:** Administrador  
**Pré-condição:** O administrador está autenticado e possui permissão de cadastro  

**Fluxo Principal:**
1. O administrador acessa o módulo "Ecopontos"
2. O administrador insere endereço completo e coordenadas GPS
3. O administrador seleciona os horários de funcionamento
4. O administrador salva e o sistema publica o ponto no mapa

---

### **CU06 – Consultar Ecopontos**

**Ator:** Usuário Visitante
**Pré-condição:** O mapa de pontos de coleta externos está carregado

**Fluxo Principal:**
1. O usuário acessa a seção “Ecopontos”.
2. O sistema exibe o mapa com todos os pontos cadastrados.
3. O usuário clica em um ponto no mapa.
4. O sistema apresenta detalhes do ecoponto (endereço, materiais aceitos, horário de funcionamento).
5. O usuário pode traçar rota até o ecoponto (opcional, se usar geolocalização).

**Fluxo Alternativo 1 (Filtragem):**
- O usuário utiliza filtros como “baterias”, “vidro”, “plástico”.
- O sistema atualiza o mapa exibindo apenas ecopontos que aceitam aquele material.

**Fluxo de Exceção (Mapa indisponível):**
- O sistema exibe mensagem: “Mapa temporariamente indisponível. Tente novamente mais tarde.”

**Pós-condição:**
O usuário visualiza informações completas sobre ecopontos disponíveis.

---

### **CU07 – Visualizar Informações Institucionais**

**Ator:** Usuário Visitante
**Pré-condição:** O sistema está funcionando corretamente

**Fluxo Principal:**
1. O usuário acessa a página “Sobre a RECICRATIU”.
2. O sistema exibe informações institucionais, incluindo missão, visão, valores e histórico da associação.
3. O usuário pode navegar por abas adicionais como “Projetos”, “Equipe” ou “Impacto Ambiental”.

**Pós-condição**
O usuário obtém informações oficiais sobre a associação.

---

### **CU08 – Administrar Assinantes de Notificações**

**Ator:** Administrador
**Pré-condição:** Administrador autenticado no sistema

**Fluxo Principal:**
1. O administrador acessa o módulo “Notificações”.
2. O sistema lista todos os e-mails cadastrados, com filtros por bairro/rota.
3. O administrador pode ativar, desativar ou remover assinantes.
4. O sistema salva as alterações e atualiza o status de cada assinante.

**Fluxo Alternativo (E-mail inexistente):**
- Se o email não estiver na lista ao tentar edição ou exclusão,
- O sistema exibe mensagem: “Assinante não encontrado.”

**Pós-condição:**
A lista de assinantes permanece atualizada.

---

### **CU09 – Gerenciar Problemas Reportados**

**Ator:** Administrador  
**Pré-condição:** Administrador autenticado  
**Regra de Negócio:** Relatórios são válidos apenas para os últimos 30 dias  

**Fluxo Principal:**
1. O administrador acessa o módulo **“Problemas Reportados”**.  
2. O sistema lista todos os relatos, com número de protocolo, data, CEP e descrição.  
3. O administrador seleciona um relato.  
4. O sistema exibe os detalhes enviados pelo usuário (incluindo anexo, se houver).  
5. O administrador marca o problema como **“Resolvido”**, **“Em análise”** ou envia resposta ao usuário.  
6. O sistema salva o status atualizado.  

**Fluxo Alternativo (Filtro de data):**
- O administrador filtra protocolos por **data**, **bairro** ou **tipo de problema**.  
- O sistema exibe apenas registros compatíveis.  

**Fluxo de Exceção:**
- Se o protocolo não existir:  
  - O sistema exibe: **“Protocolo inválido ou expirado.”**  

**Pós-condição:**
Os relatórios de problemas ficam organizados e com status atualizado.  

---

### **CU10 – Autenticar Administrador**

**Ator:** Administrador  
**Pré-condição:** O administrador possui cadastro prévio  

**Fluxo Principal:**
1. O administrador acessa a página de login.  
2. Ele informa **e-mail** e **senha**.  
3. O sistema valida as credenciais.  
4. O administrador é redirecionado para o **painel administrativo**.  

**Fluxo Alternativo (Senha incorreta):**
- O sistema exibe mensagem: **“Credenciais inválidas.”**  

**Fluxo de Exceção (Conta bloqueada):**
- Após múltiplas tentativas falhas:  
  - O sistema bloqueia a conta.  
  - O sistema envia e-mail ao administrador.  

**Pós-condição:**
O administrador está autenticado e com acesso ao painel de gerenciamento.  

---

### **CU11 – Editar ou Remover Rota Existente (opcional, mas recomendado)**

**Ator:** Administrador  
**Pré-condição:** Rota previamente cadastrada  

**Fluxo Principal:**
1. O administrador acessa o módulo **“Rotas”**.  
2. Seleciona uma rota existente.  
3. Altera dados como **bairro**, **horário**, **dia** ou **setor**.
4. Ou remove a rota existente.
5. O sistema salva as alterações e atualiza o mapa.  

**Fluxo de Exceção (Dados inconsistentes):**
- O sistema detecta sobreposição de rotas ou duplicidade.  
- Exibe mensagem: **“Conflito de rotas. Verifique os dados.”**  

**Pós-condição:**
A rota em questão será alterada para refletir o cenário mais atual.

---

### **CU12 – Editar ou Remover Ecoponto (opcional, mas recomendado)**

**Ator:** Administrador da Secretaria  
**Pré-condição:** Ponto de coleta previamente cadastrado  

**Fluxo Principal:**
1. O administrador acessa o módulo **“Ecopontos”**.  
2. Seleciona um ecoponto cadastrado.  
3. Edita **endereço**, **horários** ou **materiais aceitos**.  
4. Ou remove o ecoponto.  
5. O sistema atualiza ou remove o ponto do mapa.  

**Fluxo de Exceção (Ecoponto vinculado a notificações):**
- Se houver assinantes vinculados:  
  - O sistema solicita **confirmação dupla** antes da remoção.  

**Pós-condição:**
O Ecoponto será alterado para apresentar as novas informações ou removido do sistema.