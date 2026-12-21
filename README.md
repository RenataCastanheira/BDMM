# Projeto Neo4j - Modelação e Gestão de Big Data

## Como configurar o ambiente local

Como o Neo4j corre localmente (`localhost`), cada membro do grupo deve ter a base de dados configurada na sua própria máquina.

1. **Clonar o repositório**
   ```bash
   git clone <URL_DO_REPOSITORIO>

2. **Instalar o Neo4j Community Edition**
    Descarrega a versão para o teu sistema operativo em neo4j.com/product/community-edition.

3. **Carregar a base de dados do Moodle**
    * Descompacta o ficheiro da base de dados fornecido no Moodle (`neo4j_database` e `neo4j_transactions`).
    * Copia `neo4j_database` para `<pasta-neo4j>/data/databases/` e renomeia para neo4j (substituindo se já existir).
    * Copia `neo4j_transactions` para `<pasta-neo4j>/data/transactions/` e renomeia para neo4j (substituindo se já existir).

4. **Iniciar o Neo4j**
    * macOS/Linux: `./bin/neo4j console`
    * Windows: `bin\neo4j.bat console`

5. **Aceder no browser**
    Abre `http://localhost:7474/browser/` (login padrão: neo4j / neo4j).

Depois de adicionares estes dois ficheiros e fazeres `git push`, a tua colega só tem de seguir os passos do `README.md` e o código vai funcionar exatamente igual no computador dela. Se precisares de ajuda com os comandos do Git ou com as primeiras *queries* Cypher, diz!
