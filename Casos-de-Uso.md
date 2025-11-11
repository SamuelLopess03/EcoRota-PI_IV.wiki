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

### **CU05 – Cadastrar Ponto de Coleta Externo**

**Ator:** Administrador da Secretaria de Meio Ambiente  
**Pré-condição:** O administrador está autenticado e possui permissão de cadastro  

**Fluxo Principal:**
1. O administrador acessa o módulo "Ecopontos"
2. O administrador insere endereço completo e coordenadas GPS
3. O administrador seleciona os horários de funcionamento
4. O administrador salva e o sistema publica o ponto no mapa