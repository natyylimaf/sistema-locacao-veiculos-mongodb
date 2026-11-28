# PROMPTS.md — Uso de Inteligência Artificial

Registro dos prompts feitos para a IA durante o desenvolvimento do trabalho.

## 1. Conceitos e configuração do MongoDB

- **Prompt:**
  - "Me explica o que são coleções?"
  - "Como criar coleções?"
  - "Como jogar esse código para py?"
  - "Qual melhor Mongo para se usar, Compass ou Atlas?"
  - "Como conectar os bancos?"
- **IA Utilizada:** ChatGPT (GPT-6).
- **O que a IA fez:** Explicou o conceito de coleções no MongoDB,
    apresentando sua relação com as tabelas dos bancos de dados
    relacionais e a forma como os documentos são armazenados no formato
    BSON. Orientou sobre a criação de coleções pelo MongoDB Compass e
    pelo código, utilizando o `mongosh`. Também explicou como utilizar o
    MongoDB com Python por meio da biblioteca `PyMongo`, apresentando
    exemplos de instalação, conexão com o banco e inserção de
    documentos. Esclareceu as diferenças entre MongoDB Compass e MongoDB
    Atlas, destacando que o Compass é uma ferramenta gráfica de
    gerenciamento e o Atlas é uma plataforma de hospedagem em nuvem. Por
    fim, explicou como realizar a integração entre PostgreSQL e MongoDB
    utilizando Python como intermediário para consultar, tratar e
    transferir os dados.

## 2. Adaptação dos controllers para MongoDB

- **Prompt:** "Estou responsável pelos controllers. Me ajuda a resolver esses 7 problemas? Me oriente sobre o que precisa ser feito, por favor."
- **IA Utilizada:** Gemini.
- **O que a IA fez:** Analisou os arquivos da pasta `src/controller/`,
    verificando a migração dos sete controllers (aluguel, categoria,
    cliente, funcionário, locadora, pagamento e veículo) do PostgreSQL
    para o MongoDB. Verificou a utilização da classe `MongoQueries`, a
    conversão dos valores monetários para `Decimal128` e das datas para
    `datetime` em UTC, garantindo a compatibilidade com os validadores
    das coleções. Também analisou as regras de integridade referencial,
    verificando se as exclusões consideravam a existência de documentos
    relacionados, além das validações de CPF, CNPJ e placa e das
    verificações de duplicidade. Apontou dois possíveis aprimoramentos:
    a padronização da listagem de veículos antes das operações de
    atualização e exclusão e a validação dos dígitos verificadores do
    CPF durante o cadastro. Por fim, concluiu que os controllers estavam
    migrados e preparados para integração com o menu principal e os
    relatórios. Em uma orientação posterior, auxiliou na substituição da
    versão de `controller_veiculo.py` pela versão atualizada
    `controller_veiculo_2.py`, para manter o mesmo padrão de exibição
    dos registros antes das operações de atualização e exclusão.

## 3. Adaptação dos controllers de aluguel e pagamento

- **Prompt:** "Me ajude a fazer a parte do controller do aluguel e pagamento."
- **IA Utilizada:** Gemini.
- **O que a IA fez:** Orientou a adaptação dos controllers `controller_aluguel.py` e `controller_pagamento.py` do PostgreSQL para o MongoDB, utilizando a classe `MongoQueries` e as operações do PyMongo. Orientou também a conversão de valores monetários para `Decimal128` e datas para `datetime` em UTC antes da gravação, retornando aos tipos nativos do Python na leitura para manter a compatibilidade com os models `Aluguel` e `Pagamento`. Também tratou da geração sequencial de IDs por meio do maior identificador existente e da verificação dos relacionamentos entre as coleções. Antes de inserir um aluguel, o controlador verifica a existência dos registros vinculados em `cliente`, `locadora`, `veiculo` e `funcionario`; antes de inserir um pagamento, verifica a existência do aluguel correspondente. Na exclusão de aluguel, bloqueia a operação caso existam pagamentos vinculados.

## 4. Orientação para migração dos controllers e integração do sistema

- **Prompt:** "Estou responsável por adaptar os controllers `controller_cliente.py`, `controller_locadora.py`, `controller_categoria.py` e `principal.py` para MongoDB. Me ajude e oriente nessas alterações."
- **IA Utilizada:** ChatGPT (GPT-6).
- **O que a IA fez:** Analisou a estrutura dos controllers existentes e orientou a migração das operações CRUD do PostgreSQL para o MongoDB, preservando os models, os nomes dos métodos e as regras de negócio do projeto. Apresentou a substituição das consultas SQL por operações do PyMongo, como `find_one()`, `insert_one()`, `update_one()` e `delete_one()`. Também orientou a manutenção das verificações de existência dos registros, das restrições de CPF e CNPJ duplicados e da integridade dos relacionamentos entre as coleções.

## 5. Bibliotecas Python para MongoDB

- **Prompt:** "Quais são as bibliotecas de Python para MongoDB que vou precisar e como funcionam?"
- **IA Utilizada:** Gemini.
- **O que a IA fez:** Explicou as principais bibliotecas necessárias para trabalhar com MongoDB em Python, destacando o `pymongo` como driver oficial, o `bson` para trabalhar com tipos de dados do MongoDB e o `python-dotenv` como opção para carregar variáveis de ambiente. Também apresentou exemplos de conexão com o banco, seleção de coleções, contagem de documentos utilizando `count_documents()` e criação de relatórios com `aggregate()`, `$group`, `$sum` e `$lookup`. Orientou ainda a conferir os tipos dos campos utilizados nos relacionamentos antes de desenvolver as consultas.

## 6. Revisão e testes dos controllers migrados para MongoDB

- **Prompt:**
  - "Me ajuda a revisar o controller de cliente?"
  - "Vamos testar o controller de cliente."
  - "Me ajuda a revisar e testar os controllers de locadora, categoria, veículo e funcionário?"
  - "Vamos testar as operações de inserção, consulta, atualização e exclusão dos registros."

- **IA Utilizada:** ChatGPT (GPT-6).

- **O que a IA fez:** Analisou os controllers `controller_cliente.py`, `controller_locadora.py`, `controller_categoria.py`, `controller_veiculo.py` e `controller_funcionario.py`, verificando a adaptação das operações CRUD do PostgreSQL para o MongoDB. Orientou a revisão das consultas e operações do PyMongo, da geração sequencial de IDs, da validação de dados, da verificação de registros duplicados e da integridade referencial entre as coleções. Também auxiliou na identificação de possíveis problemas nas regras de exclusão, especialmente quando existem registros relacionados.

  Orientou e acompanhou testes práticos de consulta, listagem, inserção, atualização e exclusão. Foram utilizados registros temporários para verificar as operações sem comprometer os dados migrados. Também foram realizados testes de bloqueio de exclusão para registros vinculados a outros documentos, como veículos e funcionários associados a aluguéis. Os testes confirmaram o funcionamento das operações verificadas nos cinco controllers.

## 7. Integração do menu principal com MongoDB e testes

- **Prompt:**
  - "Me ajuda a testar o controller de aluguel?"
  - "Por que apareceu 'Nenhum registro cadastrado' na listagem de clientes?"
  - "Por que em locadoras os IDs ficaram 2, 1, 3?"
  - "O que preciso alterar para corrigir isso?"

- **IA Utilizada:** ChatGPT (GPT-6).

- **O que a IA fez:** Analisou o arquivo `principal.py` e orientou os testes de integração entre o menu principal e os controllers adaptados para MongoDB. Identificou uma divergência no arquivo `config.py`, que utilizava uma conexão local, um nome de banco diferente e nomes de coleções no plural, enquanto os controllers utilizavam o MongoDB Atlas, o banco `LocacaoVeiculos` e nomes de coleções no singular. Orientou a correção dessas configurações para que o menu principal e os controllers acessassem os mesmos dados. Também identificou que a listagem dos registros não possuía ordenação definida e orientou a utilização de `.sort()` pelo campo de identificação, garantindo a exibição dos registros em ordem crescente de ID.

  Após as correções, orientou a realização de testes práticos. A listagem de clientes foi executada com sucesso, exibindo os 9 registros migrados. Também foi realizado o teste de inserção de aluguel pelo menu principal, que cadastrou corretamente o aluguel de ID 11, utilizando registros já existentes nas coleções de clientes, locadoras, veículos e funcionários. O teste confirmou a integração entre o menu, os controllers e o MongoDB Atlas.

## 8. Correção da duplicação na listagem de registros durante atualização e exclusão

- **Prompt:**
  - "Por que aparece duplicado? Primeiro aparece REGISTROS CADASTRADOS e depois CATEGORIAS CADASTRADAS. Era para aparecer somente REGISTROS CADASTRADOS."
  - "Me ajude a identificar a causa da duplicação e corrigir sem prejudicar as operações de atualização e exclusão."

- **IA Utilizada:** ChatGPT (GPT-6).

- **O que a IA fez:** Analisou o fluxo de execução do arquivo `principal.py` e dos controllers para identificar a causa da duplicação na exibição dos registros. Identificou que a função `_executar_com_repeticao()` já chamava os relatórios para exibir os registros cadastrados antes de executar as operações de atualização e exclusão. Entretanto, os métodos dessas operações nos controllers também chamavam funções internas de listagem, fazendo com que os mesmos registros fossem exibidos novamente.

  Orientou a substituição das chamadas de listagem por verificações utilizando `count_documents({})`, mantendo a validação de existência de registros sem imprimir uma segunda listagem. As alterações foram realizadas nos arquivos `controller_cliente.py`, `controller_categoria.py`, `controller_locadora.py`, `controller_funcionario.py` e `controller_veiculo.py`, preservando as funções de listagem existentes.

  Após as alterações, foi realizado um teste no menu de exclusão de categorias, confirmando que os registros passaram a ser exibidos apenas uma vez, com o título "REGISTROS CADASTRADOS", antes da solicitação do ID.

## 9. Ajuste na exibição dos relatórios de aluguéis e pagamentos

- **Prompt:**
  - "Ajuste a ordem de exibição dos campos no relatório de aluguéis, organizando as informações conforme a sequência solicitada. Formate as datas dos relatórios de aluguéis e pagamentos para exibir somente ano, mês e dia, sem apresentar o horário. Preserve os dados armazenados e não altere os demais relatórios."
- **IA Utilizada:** ChatGPT (GPT-6).
- **O que a IA fez:** Orientou a reorganização dos campos do relatório de aluguéis e a formatação das datas dos relatórios de aluguéis e pagamentos no formato `AAAA-MM-DD`, mantendo os dados do MongoDB inalterados.
