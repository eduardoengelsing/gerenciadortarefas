<h1 align="center">📃 Gerenciamento de Tarefa: NextTask</h1>

#### Passos

Crie uma pasta, baixe o script do banco e o docker compose.

1.  **📁 Acesse a Pasta do Projeto**
    ```bash
    cd gerenciadortarefas
    ```

2.  **🔽 Subindo tudo**
    ```bash
    docker compose up -d 
    ```

3.  **⚙️ Configure o Banco de Dados**
    * Acesse o PostgreSQL e execute o script SQL para criar as tabelas necessárias. O script se encontra em: `db/db_scripts.sql`:
        ```bash
        docker exec -i tarefas-db psql -U admin -d taskmanager < db_scripts.sql
        ```
    * Execute esse passo caso o banco nao esteja populado com as tabelas "Se for a primeira vez que esta rodando o sistema".

4.  **🔽 Parando tudo**
    ```bash
    docker compose down
    ```

<p align="center">
  🚀 Acesse o sistema em produção: <a href="http://localhost:8080/">localhost</a>
</p>


## CREDITOS - SISTEMA

## 👷 Autores

* **Ângelo** - 👤 [angelosilvanno](https://github.com/angelosilvanno)
* **Ludmila Monteiro** - 👤 [ludmilamonteiro](https://github.com/LudmilaMonteiro)
* **Mateus Gomes** - 👤 [GSmateus07](https://github.com/GSmateus07)
* **Levítico Rimon** - 👤 [LEVEL303](https://github.com/LEVEL303)
* **Aluizio** - 👤 [aluiziairesjr007](https://github.com/aluiziairesjr007)

## 🛠️ Tecnologias Utilizadas

* 📞 [Google Meet](https://meet.google.com/) — Reuniões e planejamento
* 🧩 [PlantUML](https://plantuml.com/) — Diagramas UML
* 🧠 [Git e GitHub](https://github.com/) — Controle de versão e repositório
* 🧑‍💻 [VS Code](https://code.visualstudio.com/) — Editor de código
* 🗃️ [PostgreSQL](https://www.postgresql.org/) — Banco de dados relacional

**🔽 Clone o Repositório**
    ```bash
    git clone https://github.com/angelosilvanno/gerenciadortarefas.git
    ```

## 📄 Licença


Este projeto está licenciado sob a Licença Apache 2.0. Consulte o arquivo [LICENSE.md](https://github.com/angelosilvanno/gerenciadortarefas/tree/main?tab=Apache-2.0-1-ov-file) para mais detalhes.
