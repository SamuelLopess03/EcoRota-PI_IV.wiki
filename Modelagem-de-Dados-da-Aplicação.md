## 1. Modelo Conceitual do Sistema

### Visão Geral  

Este parte do documento descreve o modelo conceitual do sistema de gerenciamento de coleta de lixo, ecopontos, notificações aos cidadãos e registro de problemas.  
O objetivo é definir claramente as entidades, suas responsabilidades, principais atributos, bem como os relacionamentos fundamentais que guiam a modelagem lógica e física futura.  

### 1.1 Entidades Conceituais 

--- 

#### 1.1.1 Administrador  
Representa os usuários internos responsáveis por operar o sistema via painel administrativo.  

**Responsabilidades**  
- Acessar o painel administrativo  
- Gerenciar rotas  
- Gerenciar bairros  
- Visualizar e moderar problemas reportados  
- Cadastrar e atualizar ecopontos  
- Visualizar assinantes e estatísticas gerais  

**Atributos Principais**  
- id_administrador  
- nome  
- email  
- senha_hash  
- data_criacao
- data_atualizacao 

**Observações**  
- A autenticação é centralizada  
- Papéis de permissão podem ser adicionados futuramente (ex: superadmin, operador etc.)  

---

#### 1.1.2 Rota de Coleta  
Representa uma rota operacional realizada pelos caminhões de coleta.  

**Responsabilidades**  
- Definir dias e horários de coleta  
- Informar quais bairros são atendidos  
- Emitir notificações baseadas em horários (via assinantes → bairros → rotas)  

**Atributos Principais**  
- id_rota  
- nome_rota  
- dias_semana (lista) 
- tipo_coleta (orgânico, reciclável, ambos)
- horario_inicio  
- horario_fim  
- data_criacao
- data_atualizacao 

---

#### 1.1.3 Bairro  
Unidade territorial usada para organizar o sistema.  

**Responsabilidades**  
- Agrupar assinantes  
- Receber ecopontos  
- Receber problemas reportados  
- Ser atendido por uma ou múltiplas rotas  

**Atributos Principais**  
- id_bairro  
- nome
- latitude
- longitude
- area_geografica (opcional: polígono, CEPs, limites)  
- populacao_estimativa 
- data_criacao
- data_atualizacao 

**Observações**  
- Elemento central do modelo  
- Serve como base para derivar rotas e notificações de assinantes  

---

#### 1.1.4 Assinante de Notificação  
Usuário cidadão que deseja receber alertas sobre coleta.  

**Responsabilidades**  
- Receber notificações baseadas nas rotas do seu bairro  
- Atualizar seus dados de contato (quando permitido)  

**Atributos Principais**  
- id_assinante  
- email  
- endereco  
- id_bairro (FK)  
- data_criacao
- data_atualizacao

**Observações**  
- Não possui autenticação/login  
- As rotas são automaticamente herdadas do bairro → evita redundância 
- O cadastro e registro dessa entidade só vai acontecer quando o usuário visitante colocar um email para receber notificações
- O endereço vai ser resgatado pela geolocalização do dispositivo do usuário por meio do acesso à aplicação 

---

#### 1.1.5 Ecoponto  
Ponto físico onde cidadãos depositam resíduos.  

**Responsabilidades**  
- Armazenar informações de localização e horário  
- Informar materiais aceitos  
- Permitir exibição no mapa para usuários  

**Atributos Principais**  
- id_ecoponto  
- nome
- materiais_aceitos
- dias_coleta    
- id_bairro (FK) 
- horario_inicio  
- horario_fim 
- data_criacao
- data_atualizacao

---

#### 1.1.6 Problema Reportado  
Relato enviado por um cidadão sobre falha na coleta ou irregularidades.  

**Responsabilidades**  
- Registrar problemas da população  
- Permitir acompanhamento pelos administradores  
- Armazenar evidências (foto, vídeo, descrição)  

**Atributos Principais**  
- id_problema  
- tipo_problema (lixo não coletado, atraso, entulho, etc.)  
- descricao  
- anexos (opcional)  
- protocolo  
- status (pendente, em análise, resolvido)  
- id_bairro (FK) 
- data_criacao
- data_atualizacao

**Observações**  
- Sempre vinculado a um bairro  
- Pode gerar fluxos internos para equipe de campo

---  

### 1.2 Relacionamentos Conceituais  

#### 1.2.1 Administrador  
- Não possui relacionamentos diretos de cardinalidade com entidades de domínio.  
- Interage apenas operacionalmente.  

---

#### 1.2.2 Rota <-> Bairro  
**Cardinalidade:** N:N  

**Justificativa:**  
- Uma rota atende vários bairros.  
- Um bairro pode ser atendido por mais de uma rota.  

**Entidade Associativa:** `Rota_Bairro`  
- id_rota (FK)  
- id_bairro (FK)  
- ordem_execucao (opcional: define prioridade no trajeto)  

---

#### 1.2.3 Assinante -> Bairro  
**Cardinalidade:** N:1  

**Justificativa:**  
- Todo assinante reside em exatamente 1 bairro.  

---

#### 1.2.4 Problema Reportado -> Bairro  
**Cardinalidade:** N:1  

**Justificativa:**  
- O problema sempre ocorre em um bairro específico.  

---

#### 1.2.5 Ecoponto -> Bairro  
**Cardinalidade:** N:1  

**Justificativa:**  
- Cada ecoponto está localizado em um único bairro.  

## 2. Diagrama Entidade-Relacionamento (ER)  

Este capítulo apresenta o **Diagrama Entidade-Relacionamento (ER)**, que ilustra de forma visual as entidades do sistema de coleta de lixo inteligente e seus respectivos relacionamentos. O objetivo é fornecer uma visão clara e estruturada das conexões entre usuários, bairros, ecopontos, rotas e problemas reportados, servindo como base para a modelagem lógica e física futura.  

🔗 [Acessar o diagrama ER](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20Entidade%20Relacionamento.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22kwAca-EZIxRdLIwu0Nh4%22%3E7V1dc9o4FP01eUwGyx%2FAY0Pa7kO7m22m2%2FSJEbaC1doWI4sC%2FfUrYxtsoySq4YIh6mSmWJaFrXPP1b1HEr6yR%2FHyI8ez8DMLSHSFesHyyr67QgjZni3%2Fy0pWeYmFvF5eMuU0KMq2BQ%2F0NykKy2pzGpC0VlEwFgk6qxf6LEmIL2plmHO2qFd7YlH9W2d4SnYKHnwc7ZZ%2Bo4EI89IB6m%2FL%2FyJ0GpbfbHnD%2FMwE%2Bz%2BnnM2T4vsSlpD8TIzLZopnTEMcsEWlyH5%2FZY84YyL%2FFC9HJMr6teyx%2FLoPz5zd3DInidC54L9rO3pEX1G6%2BO7%2F6117P5Jf1nV%2Ft5Wi4VSsyt5JFzSOsHww%2B%2FaJJeKhONOTx35Io%2BATXrF5dnUqZHeUR7ch4%2FS3rI8jecqSBfI0FwX4yKvVeMiuLNrkJJV17stbshpFn%2FGyVvETTkV5NyyK8Cylk%2FX9ZRfGmE9pcsuEYHFRCUd0msjPvmyL8PKZ8ruyHHmcP%2F8vHM2L538XxDShqeBYMF6cJVyQZaXDij7%2FSFhMBF%2FJKmHFYFDPy69bbK1rYxhFM%2FagOC5INHCdwsAL455u2t6iLD8UQP8B6JbCdl6yjoopyIcWayQ5%2B0lGLJL9Yd%2BtjV72I42iRlE6wz5Npp%2FIU%2FY1zrbkS9E3WRGTnfkUrakR0iAgSQYtE1jgycbOZowmYt0P7q38kz016t24V668p5E8trbH8i%2BrzsWIJRlkdP2ERBrJgmSGUoNb4na7CKkgD%2FK2spKFdHCZYYq4NNoda5Bd28YE7N7zFlAgjjwgwAcG7%2FZ4JzgmUIi7UIgPDeLtEScxphEU5AMoyMtYymDeBvMZTtMF48E4xGkIhb2MG%2FcH%2F6sQPz7%2BsxArd5yQ%2BP4RPeFv12ZE3wN7nxMsKEvGARZgrt5yoLB3DfbtsZ%2FPMtBhke%2BDuXxk0rfX07cv8nnagYu83bTNGtTTNuTU0Xb6YGmbrUn00iwM02HyNmtwpLzNcgziHcncmpiDZW6W7nBuMFdhHuBVOl4Q8hMK%2BEPkb8owTjGWG9z1Y3gZOxB%2FHcWL1QyM9gfJ4NSwegb%2FPfBfB6djQeE8%2FkESODWiilkYA72%2BXJcEsMAfIn9TunxD%2Bc7JNjuxfQ8KfEP6juk2O9DbUA4fGd1GQ7d577O1wbXCFw1fl26snmfVY%2FtDkF2NuK52gwzbL0O7QbrajUH8YrQbpLvQwmCuwhz7PpkJEoxjOapziqMUygLAJuGR7sILYwGvqDiZkAeW0cHNw5tx%2Fq2qOOWXG%2BgvV8VRA6%2B7%2BMYAr47tpf%2BUtz9hPGQMLtAHE3K0Z%2BwM%2Fues5KixN1le9yVcD8zzGx1PQ8d7mE9Sn9OJrN1KyVPsnWkqef3GIixvAIW4bnxvG75fho5n63p4g7gyrD%2FkXgoIIU89rCscuwFdX8gLAjm4nJ96Z%2BtOyBvYT5jJwal3xtV3PpiH20ajvSvaoH%2BiNB5QwlNM3JlErgnxF5IZEAnG95zJpuN26ZzOwgzkNjbVuEMo5HUn7EoTMaw%2F84SulAoM4u02SufcB11lD7ZAw9Ee4w32qs01JBPyZlmQd3a5naMd3Bvo1TPzYt7tBRlq2HUn5wzsyqieR2MsZFAaxiS7py5ndWr8tSUdg796tBdMphPnl9I5uvsrDPAn1PIAV2UY4ndezANcl2HY33ExD25VhmPEPA0x7%2B99vbvOj%2BM012XA%2FTiOo6vjOYbwl6Hjubo6nkFchfh5brDSDeoM5irMIxnSiXkAhjvctirdcM7grsSdJVNQ4OGWZOjuqDTAq4Afvb8HgxxMsnN1J2kM5krJjs3mUZ67ywZp3PUFGUram2i%2B%2B%2BINnHRnIvuuizdwwp2eeBPiWfaRhyyezOU93AZsvhVIZoRTeTuZEFJWud8WvdahO1rKLr8yeYcm7abDPEX3Nl4F4zZfE9HvQ3V34WhJsPOCpN3%2BZ3PuEw3sKkCRJHiXvZ9py7hKR6%2Ffm0SCgkH5tQLzKdHhfAUOdZ9zko2Cv%2BqPperA4tL7%2FLeGNhjYdQz6zdfx5N1xv%2FmFog%2FPNOQNX2kof%2BSdhtZ4bp6nPcSlLRXvzip81tXmV8qrSL9oIxVY1yJlxftVQFWRq2QUz1lwmzGG%2Bjh6V5RPCilToVJqU0wJ97Il%2BJshqMDsusE%2F9vSUEhi0rM4QkiypeKx8%2Fp59lmNYfnS3rJy6W%2F0Zicv9NdAkthvc84YtSexarzQETWK0J4kVg%2BilkxidisO23lv1ThvDMN%2Bfc7AIxuodLYQpZ3AP4jHt3ZektPCY1uE9pn2ksMfqNabs%2Bn10M2hsp9b1mhZCw5th5Z9bt4mBc9PrOZuzjW8Bdqnlyv%2FWLlWxdODSXerp4qLSKjvEcoC46FjJzbDXILnVnuTDZmiE3J22gKlcLutvTeXSuk5BZeuNRUcOOoPoaEKyOTOw8Kjfr%2Fe%2B7di1cfIAP1%2Bi7nv7gF60BHJPL7rxnN%2BrjnOvWOlI2aXX8Hxo%2BCKK2lFTM3Z2%2Bi%2B2C%2B1cnX2dq%2F3m4qQGgKWUeATn6nac4NY5hUkWKiOLEki3fxCGN9tFzXWR0Jz29uW0%2B%2BYDJut4pD4HPYkmfjQPyNFCpiFynkdwvyDpkIKS01VBCR0pSLKcRq458Fpq8FZThN9pCdpr7qsYKdYrXHokdDrFyD2kYnQYGgPkOscLhRpA9pv%2BV5vG1mstAdO4XF%2FYmsbum1eLmoi1YbE85IyJanXZOeFnFpCsxv8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)