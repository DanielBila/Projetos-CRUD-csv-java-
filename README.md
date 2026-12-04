# Projetos CRUD em Java com CSV

Coleção de 6 sistemas de cadastro (CRUD) feitos em **Java** com interface gráfica em **Swing**, usando um arquivo **CSV** como banco de dados.

Todos os projetos seguem a mesma arquitetura, mudando apenas o contexto de cada cadastro.

![Catálogo de Filmes](docs/MoviesCatalog.png)

## Projetos

| Projeto | Campos | Arquivo |
|---|---|---|
| `BooksCatalog` | Título, Autor, Ano de Publicação, Gênero | `books.csv` |
| `MoviesCatalog` | Título, Diretor, Ano de Lançamento, Gênero | `movies.csv` |
| `StudentsCatalog` | Nome, Idade, Curso, Matrícula | `students.csv` |
| `ProductsCatalog` | Nome do Produto, Preço, Categoria, Código | `products.csv` |
| `EmployeesCatalog` | Nome, Cargo, Salário, Data de Admissão | `employees.csv` |
| `EventsCatalog` | Nome do Evento, Local, Data, Organizador | `events.csv` |

## Funcionalidades

- Escolha da pasta do arquivo ao iniciar (o CSV é criado automaticamente se não existir)
- Listagem dos registros em uma tabela
- Adicionar, editar e apagar registros
- Todas as alterações são salvas no arquivo CSV na hora
- Validação dos campos no formulário

## Estrutura

Cada projeto é dividido em três camadas:

```
src/
├── Entities/   → classes do modelo (ex.: Book, Genre)
├── Services/
│   ├── ListService.java  → gerencia a lista em memória e chama o CsvServices
│   └── CsvServices.java  → lê e grava o arquivo CSV
└── GUI/
    └── MainWindow.java   → interface gráfica (Swing)
```

Fluxo: `MainWindow` → `ListService` → `CsvServices` → arquivo `.csv`

## 🚀 Como executar

Pré-requisito: **JDK 17** ou superior.

### Pelo terminal

Entre na pasta do projeto desejado, compile e execute (exemplo com o `BooksCatalog`):

```bash
git clone https://github.com/DanielBila/Projetos-CRUD-csv-java-.git
cd Projetos-CRUD-csv-java-/BooksCatalog
javac -d bin $(find src -name "*.java")
java -cp bin GUI.MainWindow
```

Ao abrir, o programa pede a pasta do arquivo CSV. Escolha a própria pasta do projeto para usar os dados de exemplo que já vêm no repositório (ex.: `books.csv`), ou outra pasta para começar com um arquivo vazio.

### Pelo Eclipse

Cada pasta é um projeto Eclipse. Use *File → Import → Existing Projects into Workspace*, selecione a pasta do repositório (os 6 projetos aparecem) e execute `GUI.MainWindow` como *Java Application*.

## 📸 Telas

<details>
<summary>Ver os 6 catálogos</summary>

| Livros | Filmes |
|---|---|
| ![Livros](docs/BooksCatalog.png) | ![Filmes](docs/MoviesCatalog.png) |

| Alunos | Produtos |
|---|---|
| ![Alunos](docs/StudentsCatalog.png) | ![Produtos](docs/ProductsCatalog.png) |

| Funcionários | Eventos |
|---|---|
| ![Funcionários](docs/EmployeesCatalog.png) | ![Eventos](docs/EventsCatalog.png) |

</details>

## 🧠 Conceitos aplicados

- **CRUD** completo (criar, listar, editar e apagar)
- **Persistência em arquivo** CSV com leitura e escrita (`java.io`)
- **Separação em camadas**: entidades, serviços e interface gráfica
- **Swing**: `JFrame`, `JTable`, `JFileChooser`, formulários com `JOptionPane`
- **Enums** para campos com valores fixos (ex.: gênero de livros e filmes)
- Validação de dados de entrada e tratamento de exceções

## 🛠️ Tecnologias

- Java 17+
- Swing
- CSV
- Eclipse IDE

## 👤 Autor

**Daniel Bila** — [GitHub](https://github.com/DanielBila)
