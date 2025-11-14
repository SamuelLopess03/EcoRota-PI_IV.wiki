### RNF01 - Desempenho
* O sistema deve responder à busca por endereço em até 2 segundos
* Tempo de resposta < 2s para 95% das requisições
### RNF02 - Usabilidade
* O usuário deve localizar o dia de coleta em no máximo 3 cliques 
* Número de interações ≤ 3 da homepage ao resultado
### RNF03 - Segurança 
* O sistema deve armazenar senhas de administradores com bcrypt   
* Custo mínimo de 12 rounds e salt único por senha
### RNF04 - Confiabilidade
* O site deve manter disponibilidade operacional                  
* Uptime ≥ 99,5% mensal (exceto manutenção agendada)
### RNF05 - Desempenho
* O mapa interativo deve carregar inicialmente em até 4 segundos  
* Tempo de carregamento < 4s em conexão 3G simulada
### RNF06 - Usabilidade
* O site deve atender padrões de acessibilidade (eMAG)                 
* Conformidade ≥ 95% com WCAG 2.1 nível AA em auditoria automatizada
### RNF07 - Escalabilidade
* O sistema deve suportar carga simultânea de usuários            
* Suportar 1000 usuários concorrentes sem degradação > 20% no tempo de resposta