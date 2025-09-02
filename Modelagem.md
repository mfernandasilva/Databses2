# Databases

## 1. Diagrama DER (Modelo Conceitual)
O **DER** mostra as entidades (coisas importantes) e como elas se relacionam, sem pensar em tabelas ainda.

**Entidades:**
- **Jogadora** → nome, idade, posição  
- **Time** → nome, cidade  
- **Partida** → data, local, placar  

**Relacionamentos:**
- Uma **Jogadora** pertence a um **Time**  
- Um **Time** participa de várias **Partidas**  

**DER em ASCII:**

Jogadora --- pertence --- Time --- participa --- Partida

---

## 2. Diagrama MER (Modelo Lógico)
O **MER** mostra como o DER vira tabelas e colunas para o banco de dados.

### Tabela Jogadora
| Coluna      | Tipo     | Observação                  |
|------------|---------|-----------------------------|
| id_jogadora | INT     | PK                          |
| nome        | VARCHAR |                             |
| idade       | INT     |                             |
| posicao     | VARCHAR |                             |
| id_time     | INT     | FK → Time.id_time           |

### Tabela Time
| Coluna  | Tipo     | Observação |
|---------|---------|------------|
| id_time | INT     | PK         |
| nome    | VARCHAR |            |
| cidade  | VARCHAR |            |

### Tabela Partida
| Coluna           | Tipo     | Observação           |
|-----------------|---------|---------------------|
| id_partida       | INT     | PK                  |
| data             | DATE    |                     |
| local            | VARCHAR |                     |
| id_time_casa     | INT     | FK → Time.id_time   |
| id_time_visitante| INT     | FK → Time.id_time   |
| placar           | VARCHAR |                     |

---

## 3. Relacionamentos
- **Um para muitos (1:N)** → Um time tem várias jogadoras  
- **Muitos para muitos (N:N)** → Um time participa de várias partidas, e cada partida envolve dois times (poderia usar tabela extra `Time_Partida` se necessário)  

---

## 4. Normalização
Organizar os dados para **evitar repetição e erros**.

### 4.1 Primeira Forma Normal (1FN)
- Cada campo deve ter **um único valor**  
- ERRADO: `posicoes = "levantadora, atacante"`  
- CERTO: cada jogadora tem **uma posição por registro**

### 4.2 Segunda Forma Normal (2FN)
- Remover dados que **dependem apenas de parte da chave**  
- Exemplo: se Partida tem `nome_time_casa` e `id_time_casa`, o **nome do time depende do time, não da partida** → mover para tabela Time  

### 4.3 Terceira Forma Normal (3FN)
- Remover dados que **dependem de outros dados que não sejam a chave primária**  
- Exemplo: se Jogadora tem `cidade_time`, isso depende do Time → colocar na tabela Time
