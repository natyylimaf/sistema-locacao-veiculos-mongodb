# Sistema de Locação de Veículos 🚗 (Python + MongoDB)

Projeto desenvolvido em grupo como trabalho acadêmico da disciplina de **Banco de Dados** do curso de **Análise e Desenvolvimento de Sistemas**.

Esta é a versão do sistema que utiliza **MongoDB** (banco de dados NoSQL orientado a documentos). Ela é a evolução do projeto original em PostgreSQL: o modelo relacional foi migrado para coleções e todo o CRUD e os relatórios foram reescritos para o MongoDB.

## 🎓 Informações acadêmicas

- **Disciplina:** Banco de Dados
- **Curso:** Análise e Desenvolvimento de Sistemas
- **Turma:** 4DC1
- **Professor:** Howard Roatti

## 👥 Integrantes

- [Bryan Monteiro](https://github.com/anonimo172006)
- [Davi Pitangui](https://github.com/davzhin)
- [Gabryel Modesto](https://github.com/Gabryel-Modesto)
- [Nathália Lima](https://github.com/natyylimaf)
- [Walisson Pastori](https://github.com/WalissonP)

## 🎥 Apresentação do projeto

[Assistir ao vídeo de apresentação](https://youtu.be/3E9Lyb73BNo?si=3v2SvTBQxnCUfTQ7)

## 📋 Descrição

O Sistema de Locação de Veículos é uma aplicação de terminal desenvolvida em Python, integrada ao **MongoDB**, responsável pelo gerenciamento das operações de uma locadora de veículos.

O sistema permite inserir, atualizar e excluir clientes, locadoras, categorias, veículos, funcionários, aluguéis e pagamentos, além de gerar relatórios a partir de **pipelines de agregação** do MongoDB (`$lookup`, `$group`, `$project`, entre outros).

Como o MongoDB não possui chaves estrangeiras nativas, as regras de **integridade referencial** (verificar se o registro relacionado existe antes de inserir e impedir exclusões de registros com vínculos) são garantidas pela camada de controllers da aplicação. Já os tipos, campos obrigatórios e valores permitidos são garantidos pelo próprio banco, por meio de validadores `$jsonSchema`.

## 🛠 Tecnologias utilizadas

- Python 3.10+
- MongoDB (executado em contêiner Docker)
- PyMongo (`pymongo`)
- Psycopg2 (`psycopg2-binary`) — usado **apenas** no script de migração a partir do PostgreSQL
- PostgreSQL (origem da migração)
- Docker e Docker Compose
- Ubuntu Linux
- Git e GitHub

## 📂 Estrutura do projeto

```text
sistema-locacao-veiculos-mongodb/
├── diagrams/       -> Diagrama relacional original (Mermaid e PDF)
├── sql/            -> Scripts SQL do projeto PostgreSQL (origem da migração)
├── src/
│   ├── conexion/   -> Conexão com o MongoDB (e com o PostgreSQL, para a migração)
│   ├── controller/ -> Controladores com o CRUD e as regras de negócio
│   ├── model/      -> Classes e entidades do sistema
│   ├── reports/    -> Relatórios e pipelines de agregação do MongoDB
│   ├── sql/        -> Consultas SQL dos relatórios da versão PostgreSQL
│   ├── utils/      -> Configurações, menus e splash screen
│   ├── createCollectionsAndData.py
│   │               -> Cria coleções, validadores e índices e migra os dados
│   ├── create_tables_and_records.py
│   │               -> Criação das tabelas na versão PostgreSQL
│   ├── principal.py
│   │               -> Arquivo principal da aplicação
│   └── requirements.txt
│                   -> Dependências do projeto
├── .gitignore      -> Arquivos ignorados pelo Git
├── LICENSE         -> Licença do projeto
├── PROMPTS.md      -> Registro do uso de ferramentas de IA
└── README.md       -> Documentação do projeto
```

## ⚙ Funcionalidades

- Inserção, atualização e exclusão de clientes, locadoras, categorias, veículos, funcionários, aluguéis e pagamentos.
- Gerenciamento de aluguéis: cadastro, atualização de status (`ATIVO`, `FINALIZADO`, `CANCELADO`) e registro da data real de devolução.
- Geração automática de IDs sequenciais para os novos registros.
- Validação de CPF (formato e dígitos verificadores).
- Validação dos registros relacionados antes de inserir (cliente, locadora, veículo e funcionário existentes em um aluguel, aluguel existente em um pagamento, etc.).
- Proteção contra exclusão de registros que possuem vínculos com outras coleções.
- Validação de datas (devolução prevista e real não podem ser anteriores à retirada) e de valores (não negativos).
- Relatórios de todas as entidades, incluindo relatórios com `$lookup` e `$group`.
- A senha dos funcionários é omitida nos relatórios.

## 🗄 Banco de Dados

O banco padrão se chama `LocacaoVeiculos` e possui **7 coleções**, uma para cada entidade do modelo original:

| Coleção       | Campo identificador | Descrição                           |
| ------------- | ------------------- | ----------------------------------- |
| `cliente`     | `id_cliente`        | Clientes da locadora                |
| `locadora`    | `id_locadora`       | Unidades/locadoras                  |
| `categoria`   | `id_categoria`      | Categorias de veículos              |
| `veiculo`     | `id_veiculo`        | Veículos (referencia a categoria)   |
| `funcionario` | `id_funcionario`    | Funcionários                        |
| `aluguel`     | `id_aluguel`        | Aluguéis (referencia cliente, locadora, veículo e funcionário) |
| `pagamento`   | `id_pagamento`      | Pagamentos (referencia o aluguel)   |

### Modelagem

Os relacionamentos do modelo relacional foram mantidos por **referência**: cada documento guarda o `id_*` do documento relacionado (equivalente à chave estrangeira) e os relatórios juntam as coleções com `$lookup`. Os IDs originais do PostgreSQL são preservados nos campos `id_*`, e o MongoDB gera o `_id` automaticamente.

```text
cliente ──┐
locadora ─┤
veiculo ──┼──< aluguel >──< pagamento
funcionario ┘
categoria ──< veiculo
```

Exemplo de documento da coleção `aluguel`:

```json
{
  "id_aluguel": 1,
  "id_cliente": 1,
  "id_locadora": 1,
  "id_veiculo": 1,
  "id_funcionario": 1,
  "data_retirada": "2026-10-01T00:00:00Z",
  "data_devolucao_prevista": "2026-10-05T00:00:00Z",
  "data_devolucao_real": null,
  "valor_total": "480.00",
  "status": "ATIVO"
}
```

### Validadores, tipos e índices

- **Validadores `$jsonSchema`:** cada coleção é criada com campos obrigatórios e tipos definidos (`validationLevel: strict` e `validationAction: error`). Os campos `status` (aluguel e pagamento) e `metodo` (pagamento) possuem valores permitidos (`enum`):
  - Status do aluguel: `ATIVO`, `FINALIZADO`, `CANCELADO`
  - Status do pagamento: `PENDENTE`, `PAGO`, `CANCELADO`
  - Método de pagamento: `DINHEIRO`, `PIX`, `CARTAO_CREDITO`, `CARTAO_DEBITO`
- **Tipos BSON:** valores monetários são armazenados como `Decimal128` e datas como `Date` em UTC.
- **Índices únicos:** os `id_*` de todas as coleções, além de `cpf` (cliente e funcionário), `cnpj` (locadora), `nome` (categoria), `placa` (veículo) e `email` (funcionário).
- **Índices de relacionamento:** `id_categoria` em `veiculo`, os quatro `id_*` de relacionamento em `aluguel` e `id_aluguel` em `pagamento`, para acelerar os `$lookup`.

## ▶ Configuração do ambiente e migração dos dados

O projeto utiliza PostgreSQL como banco de dados de origem e MongoDB como banco de destino. A migração dos dados é realizada pelo script `src/createCollectionsAndData.py`.

### Pré-requisitos

- Ubuntu Linux (servidor disponibilizado pelo professor)
- Python 3.10 ou superior
- Docker e Docker Compose (serviços `postgres` e `mongo`)
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/natyylimaf/sistema-locacao-veiculos-mongodb.git
cd sistema-locacao-veiculos-mongodb
```

### 2. Iniciar os serviços do banco de dados

No servidor Ubuntu disponibilizado pelo professor, os serviços são executados por meio do Docker Compose.

```bash
cd ~/database_services
docker compose up -d postgres mongo
```

### 3. Criar e ativar o ambiente virtual

Volte para a pasta do projeto:

```bash
cd ~/sistema-locacao-veiculos-mongodb

python3 -m venv venv
source venv/bin/activate
```

Caso o suporte a ambientes virtuais ainda não esteja instalado:

```bash
sudo apt update
sudo apt install python3-venv
```

### 4. Instalar as dependências

Na raiz do projeto, execute:

```bash
pip install -r src/requirements.txt
```

### 5. Configurar a conexão com o MongoDB

Configure as variáveis de ambiente para conectar ao MongoDB disponibilizado pelo servidor:

```bash
export MONGO_URI="mongodb://USUARIO:SENHA@localhost:27017/?authSource=admin"
export MONGO_DATABASE="LocacaoVeiculos"
```

Substitua `USUARIO` e `SENHA` pelas credenciais configuradas no serviço MongoDB.

| Variável | Descrição |
|---|---|
| `MONGO_URI` | String de conexão com o MongoDB |
| `MONGO_DATABASE` | Nome do banco de dados. Padrão: `LocacaoVeiculos` |

### 6. Configurar a conexão com o PostgreSQL

Acesse a pasta `src`:

```bash
cd src
```

Configure o arquivo de autenticação:

```bash
nano conexion/passphrase/authentication.postgres
```

Informe as credenciais no formato:

```text
usuario,senha
```

Salve o arquivo utilizando `Ctrl + O`, `Enter` e `Ctrl + X`.

O banco de dados utilizado no servidor do professor é `postgres`. Configure a variável:

```bash
export PGDATABASE=postgres
```

Também podem ser configuradas as seguintes variáveis de ambiente:

| Variável | Descrição |
|---|---|
| `POSTGRES_USER` | Usuário do PostgreSQL |
| `POSTGRES_PASSWORD` | Senha do PostgreSQL |
| `POSTGRES_HOST` | Endereço do servidor. Padrão: `localhost` |
| `POSTGRES_PORT` | Porta de conexão. Padrão: `5432` |
| `PGDATABASE` | Nome do banco de dados |

### 7. Executar a migração

Ainda dentro da pasta `src`, execute:

```bash
python3 createCollectionsAndData.py
```

O script realiza automaticamente as seguintes operações:

- Conexão com o PostgreSQL e o MongoDB.
- Criação das coleções e aplicação dos validadores.
- Criação e verificação dos índices.
- Consulta dos registros armazenados no PostgreSQL.
- Inserção ou atualização dos documentos no MongoDB.
- Contagem dos documentos por coleção.

### 8. Resultado da migração

Na execução realizada no servidor do professor, foram migrados 22 registros, distribuídos entre as sete coleções:

| Coleção | Registros |
|---|---:|
| cliente | 3 |
| locadora | 2 |
| categoria | 3 |
| veiculo | 5 |
| funcionario | 3 |
| aluguel | 3 |
| pagamento | 3 |
| **Total** | **22** |

A execução foi concluída com sucesso, com a criação das sete coleções e a inserção dos registros correspondentes.

**Observação:** as quantidades apresentadas correspondem aos dados disponíveis no PostgreSQL do servidor durante essa execução. Os resultados podem variar conforme a base de dados utilizada.

### 9. Executar o sistema

Ainda dentro da pasta `src`, execute:

```bash
python3 principal.py
```

**Obs.:** a aplicação deve ser executada de dentro da pasta `src`, pois os imports dos módulos utilizam essa estrutura.

> **Importante:** não compartilhe arquivos de autenticação, senhas ou strings de conexão com credenciais no repositório. Utilize variáveis de ambiente e mantenha os arquivos sensíveis protegidos pelo `.gitignore`.

## 🧭 Menu do sistema

```text
1 - Relatórios
2 - Inserir registros
3 - Atualizar registros
4 - Remover registros
5 - Sair
```

Nas opções 2, 3 e 4 é possível escolher a entidade (clientes, locadoras, categorias, veículos, funcionários, aluguéis e pagamentos). Datas devem ser informadas no formato `AAAA-MM-DD` e valores aceitam ponto ou vírgula (ex.: `120,50`).

## 📊 Relatórios disponíveis

- **Clientes, Locadoras, Categorias, Veículos e Funcionários:** listagens simples das coleções, ordenadas pelo identificador (a senha dos funcionários não é exibida).
- **Aluguéis:** pipeline de agregação com vários `$lookup` e `$unwind`, juntando aluguel, cliente, locadora, veículo e funcionário, com datas, valor e status. Aluguéis ainda não devolvidos aparecem como "Não devolvido".
- **Pagamentos:** listagem dos pagamentos com aluguel relacionado, valor, data, método e status.
- **Faturamento por categoria:** pipeline com `$match` (ignora aluguéis cancelados), `$lookup` (aluguel → veículo → categoria), `$group` com `$sum` e `$avg`, e `$sort` por faturamento. Exibe, por categoria, o total de aluguéis, o faturamento e o ticket médio.

## 📚 Conceitos e recursos utilizados

- Programação Orientada a Objetos (POO)
- CRUD (Create, Read, Update e Delete)
- Integração entre Python e MongoDB com PyMongo
- Bancos de dados NoSQL orientados a documentos
- Coleções, documentos e BSON
- Modelagem por referência entre coleções
- Validação de esquema com `$jsonSchema`
- Índices únicos e de relacionamento
- Pipelines de agregação (`$lookup`, `$unwind`, `$group`, `$match`, `$project`, `$sort`)
- Migração de dados entre bancos (PostgreSQL → MongoDB)
- Tratamento de exceções e validação de dados
- Integridade referencial implementada na aplicação
- Organização do código em camadas (Model, Controller e Reports)

## 🔄 Diferenças em relação à versão PostgreSQL

| Aspecto                | PostgreSQL                         | MongoDB                                            |
| ---------------------- | ---------------------------------- | -------------------------------------------------- |
| Estrutura              | Tabelas e linhas                   | Coleções e documentos (BSON)                       |
| Esquema                | `CREATE TABLE` com tipos e `NOT NULL` | Validadores `$jsonSchema`                       |
| Chaves estrangeiras    | `FOREIGN KEY` no banco             | Referências por `id_*` verificadas nos controllers |
| Junções                | `JOIN`                             | `$lookup` em pipelines de agregação                |
| Agrupamentos           | `GROUP BY`                         | `$group`                                           |
| Valores monetários     | `NUMERIC(10,2)`                    | `Decimal128`                                       |
| Datas                  | `DATE`                             | `Date` em UTC                                      |
| Execução               | Contêiner Docker                   | Contêiner Docker                                   |

## 🤖 Uso de Inteligência Artificial

Os prompts utilizados durante o desenvolvimento do projeto, juntamente com as respostas das ferramentas de IA, estão documentados no arquivo [PROMPTS.md](PROMPTS.md).

---

Projeto desenvolvido para fins acadêmicos.
