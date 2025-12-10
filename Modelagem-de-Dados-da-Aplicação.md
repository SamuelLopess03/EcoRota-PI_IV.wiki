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
- criado_por_admin_id
- atualizado_por_admin_id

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
- id_rota
- criado_por_admin_id
- atualizado_por_admin_id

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
- id_bairro 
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
- criado_por_admin_id
- atualizado_por_admin_id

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
- resolvido_por_admin_id

**Observações**  
- Sempre vinculado a um bairro  
- Pode gerar fluxos internos para equipe de campo

---  

### 1.2 Relacionamentos Conceituais  

#### 1.2.1 Administrador <-> Rota 
**Cardinalidade:** 1:N  

**Justificativa:**  
- Um administrador gerencia várias rotas.  
- Uma rota é gerenciada por um admin.

---

#### 1.2.2 Administrador <-> Bairro
**Cardinalidade:** 1:N  

**Justificativa:**  
- Um administrador gerencia vários bairros.  
- Um bairro é gerenciado por um admin.

---

#### 1.2.3 Administrador <-> Ecoponto
**Cardinalidade:** 1:N  

**Justificativa:**  
- Um administrador gerencia vários ecopontos.  
- Um ecoponto é gerenciado por um admin.

---

#### 1.2.4 Administrador <-> Problemas Reportados
**Cardinalidade:** 1:N  

**Justificativa:**  
- Um administrador resolve vários problemas reportados.  
- Um problema reportado é resolvido por um admin.

---

#### 1.2.5 Rota <-> Bairro  
**Cardinalidade:** 1:N  

**Justificativa:**  
- Uma rota atende vários bairros.  
- Um bairro pode ser atendido por uma rota.  

---

#### 1.2.6 Ecoponto -> Bairro  
**Cardinalidade:** N:1  

**Justificativa:**  
- Um ecoponto é cadastrado em um único bairro.  

---

#### 1.2.7 Problema Reportado -> Assinante
**Cardinalidade:** N:1  

**Justificativa:**  
- O problema é criado por apenas um assinante.
- Um assinante pode criar vários problemas.  

---

#### 1.2.5 Assinante -> Bairro  
**Cardinalidade:** N:1  

**Justificativa:**  
- Cada assinante só pode pertencer a um único bairro.
- O bairro pode ter diversos assinantes. 

## 2. Diagrama Entidade-Relacionamento (ER)  

Este capítulo apresenta o **Diagrama Entidade-Relacionamento (ER)**, que ilustra de forma visual as entidades do sistema de coleta de lixo inteligente e seus respectivos relacionamentos. O objetivo é fornecer uma visão clara e estruturada das conexões entre usuários, bairros, ecopontos, rotas e problemas reportados, servindo como base para a modelagem lógica e física futura.  

🔗 [Acessar o diagrama ER](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Diagrama%20Entidade%20Relacionamento.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22kwAca-EZIxRdLIwu0Nh4%22%3E7V3vc5s4E%2F5r8jEexE%2FzsUnavjPX3uWS6bXpl4xsFJsrRj6Qa7t%2F%2FStsZIMQjgyIkEadzNQIIYOefVa7q118YV0vNh8TuJx%2FxgGKLkwj2FxYNxemaRqmS%2F%2FLWrb7FmC4ecssCYO87dhwH%2F5CrGPeugoDlJY6EowjEi7LjVMcx2hKSm0wSfC63O0JR%2BVvXcIZqjTcT2FUbf0aBmS%2Bbx2b3rH9fyiczdk3A9ffn5nA6Y9Zgldx%2Fn0xjtH%2BzAKyYfJnTOcwwOtCk%2FX%2BwrpOMCb7T4vNNYqyeWUztr%2FuQ83Zwy0nKCYyF%2FxzaUXfzC9mun6Y%2Fu1euv%2FGP8GlVx0lHzglWzY76TpcRJA%2BmHX1hGNyn58x6PF0HkbBJ7jFq%2BzqlNDpYEdXc5yEv2h%2FGNFTgDbQ0wnJwaciU%2Bxxn12Zj5mglPa5ZbcEuKbPcFPq%2BAmmhN0NjiK4TMPJ7v6yCxcwmYXxFSYEL%2FJOMApnMf08pWOhhD3T%2Fq6ATY%2F3z%2F8TRqv8%2Bd8FizAOU5JAgpP8LEoI2hQmLJ%2FzjwgvEEm2tMu8IDCmkfNhfZSug2CwYRx%2F5Jr7ppxHrj8aO7mU5xI%2BO3zBEWr6IUf7DOSBQIBOiUhBHuiTkx2cCf6BrnFEJ8W62Uk%2BncwwirimdAmnYTz7hJ6yr7GPLXf5BGVNmM7oU7TjxzwMAhRn%2BGICCZwchG2Jw5js5sG5on90%2Bq6NkXPh0Hu6psfgeEz%2Fsu4JucZxhlu4e0JEJWWNMmkpYU7Bu1rPQ4Lu6W1lLWuq5TLpJAsmuRWRoFPbRA4so14McsyZLu0c8LHGuzneMVwgVYg7qhD3NeLNEUcLGEaqIB%2BrgpwZVBrzJpgvYZqucRI8zmE6V4U9NR7bg%2F%2BFkH8%2F%2FrUmW%2BcxRovbb%2BYT%2FHqpV%2FQW2E8TBEmI48cAEmWqHtiqsHc09s2xXy0z0NUi7ylT%2Bab24Z734e7o8zQE16z6bmBc9t0cC5TQtm1DFdqWJNGZWGimq%2FHbDiKg2m%2Bj8qwRH4bnxmOuzHMDssu5xlyEeQC36eMaoR%2BqgO%2FCfxOacYK1XOMub8NT2wFNd1Y82S6V0b4TD04Mq6vxb4H%2Fzjh9JKE6jd%2BJAydGVLAVo6GXD9fFgVrgu%2FDfhCpfU35wYZuKbW%2BoAl%2BTfmBxmwr0VgfQ37t%2F%2FHHvQWTcf7c%2FbtLL2d3Yu7S0rdea%2BCh4nGwfYbY%2F%2F5i59oYyMXCViYEO6LRXAZwYKJIBX5XtZ%2BoQrkQI9%2F0U7wSvGb7O81FczyoD7vmqorimLOlNTfrfI4prykZxNeIixF9lFNeUTbnSmIswh9MpWmZr%2B4Ku8EkIo1SVBChLxzFlU7C0BAht%2FGM8Nwvpq4JfYUaOXuffajyXfbmG%2FveN54qBl03D08CLbXuqP%2BntT3Ayx1idoa8spCu9d6%2Fxrw%2FoDD%2BmK8Zee3nD38zpIpQbzxzny%2Fefyx%2Bbu%2FSXv%2FG%2Bzj58kc6%2F1uDXgt9fQL%2BLYK5QCmS3dbQU1Kv%2FvqTAUhbvE%2B3u6ZA%2Bj%2Fb9apJOk3BCezdBWFRWywf1gW3wzFcV1ZfeyrM09X%2BPqL4la%2B9pxIVOfpc1lirC%2BmIjX3aF16CLQIdBQJeX1xfLt2QT9TTsLxjXURfL16p%2B8K69uvJa6belaPRfKKinMKAv2MbXrhwP8R3KBIh67rcJpkMvmuEsUWsLDIez7lW9IsmS3b1nEqJJ%2F8r9OVa2rRFv9v6UPfWVFt8py9aypZd4jb2o5hZlkbxlZuO9OtfOlrbtNfTiNB2yGnZ2lhh22Z16DbvQqE%2BiR0ioTTpfoOyehuzUifGXjuho%2FMWrPcHUm3h9Hp0tW3apga8J5aXtNu76StASbtBL79Jp8AXgJyjF0c%2BeKu7UJWpp1T%2F4aG4niVpi9LX%2BH3g0V12tra2juRLR3D9bb9VJ1NsCg39torJQri0byrU143%2BPUK4jG8rViIsQf50Ft7JWncZchHlEbTqyCpThrq7MVtae07gLccfxTCnw6pJyZCvsNfAi4K%2Ff3yqDXFnU1pHdp9OYizBf4uUq2jvvdMBwMfSUHCHttTU%2F%2FOiNugJbbdkPPXqj7qWJ2sJvuXOTNP8hjBd9TaJsioYGvlblv67iWrEYyKZsaDGo1%2F2vqrpWbALkBiAKKr%2Freyqqj%2BLgXfZrwUeQC5O1%2BxVfFOSg7a8lMJkhGTErzLF46hKUGd0%2Fy3crmpf80tv9my5ZqNznIuWuYZWHSPEqmaLbw%2FsxP9QNNC4P5LE4KRto%2F8iVgXYwHZ6nOXJM2vJfcs5pcnH4uawigCehL8C62xQpEK4AqoggbDck2QvzVSb44RRG7%2FL2Sb51UqUPGI3%2BlCaLEPFNQ%2FwPRm8OG3txOBsBPz2lSA1gQDXV0CYk3wqfH7LPVCHuj242hVM32%2FPoyUo1VdNzDDqi59jgBuKL1VXT02xJT4Eo9EZPYzQCL0NP7sXBLCypnp0sQUGKnTsZ3DfdwPV3cvfuIfrv%2FXx99c%2FfibMKLofKYqunRRbYgI9hcEDK0tgD45Ff%2BOeUhrXpQmIY9uGsxylzxRxnZU2NOS7IiumT4y%2B0BHMWWH8cZ0VJA%2BL4gdcPeb%2F2HO9ppQaWW8bRHDfkODCfG0kxj1nBUmMeM8F6IVN6IGs1Z6kp5LHVIY%2Bt7nlsvCoeO9xrnVzbKi25TVl9sLiZg%2BydHFc1x%2B22HK8KyltYq%2FlAVG8cdwbH8e7t8b6CXhWOe6AbjlfGHdv9stpty2pHr9zmJRddVsjqLr1se6CsNvtauXkcAfWFGxJ5zL0KxAc9E7mtKy3Ypnp7y3N%2FrrTTpSvdishDW2oBh4nPL4nSnOSDaH0vrk5bt9jRbrFpmhxonXDyVETqmXqsOVxmH5M5XkxWabZNjpKQfnVWzsRab49Nz%2B2MVyqiKkjQ8Z9wsmj2WgNXsDnO5O%2FAE34ZdMb1mMnulgtn2BzmDE%2BzMrgwVjbD%2FKac41mKJlhQUT6ECZ6gLLO%2FPwlWN8GC5K8hTHAYT6NVgNTNsMGFmH2rAx0hTKwS5FUNYYYTNAtTek7ZFJuGP3LNnib5nKylgvV5CrCGbmRMH%2Bdb8aDgSGaHR09yd8RcSYXup1%2FB%2Fgyjp9bMoRMCt4UOeS5erRXkcVawOy6C%2Flx34AFORvbfX5frUb7YYFGpc01uiwtn2eqSRoSiyAx%2BGYv7FC%2FelsHNnpo5wYADrROLW4zXOSldavVQrk9A9%2FrE7CmcZXncEu37I7Nh9pdjPT%2BWai6bLbkMqmbDG4hoVfIzgYptZfGED9T7eAnTrRMPRDzLdoc6Ewx1995TojPrjbB6k8bmXMvGthE3kOX1bBs5bfVpNcz8BowjfgOfG0ChNu3SR%2BuG5wqMo77y4nnPxOM9E%2BmEWpcfiLsXxTQ%2Bp2zlpFxps6gnIsuVqfRvFl2YbsTKEOMZPZplR7u3aq6yovyUdaBPXe4jDeGZdpTLcauTjQgxJmaHyrWboiMFyrWvcoVxZcuuoXIFBiurrxtJtXa1WmpXJlhau%2FalXbt0hzoqHzzDHTrGv48h74fiuZr4t6QG6NuNqrGZTM6INk5qAee87nzsu9z9mdA3n4Bp8S8MkY6Y8QP5%2FSqutt6dqb27XkPfojcFDsEqVB4sczi6mr5Xj1o7I69hsuxJvAaXLTsMFW9X3rjhnVSXfH%2BQx0vltLZnGCNm3DIx4vPEZBW3ax3H6ktZn5Gse1Ky37Sy7i8Ux754QIrkHG9RsY2pKDP4XA009s%2FTQHx%2Fli1c65sCdsviC55RWa5bUVkOXyMg%2FW4OH%2FBjsaftS4Ux8jVWYYxTb9xR5n9noIkSo4cJxqTYnc7Q%2FDMOUNbj%2Fw%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)