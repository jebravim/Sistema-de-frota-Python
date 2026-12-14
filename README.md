# Sistema de Gestão de Frota

Este projeto foi desenvolvido com o objetivo de praticar Programação Orientada a Objetos (POO) em Python através da implementação de um sistema de gerenciamento de frota de veículos.

O sistema permite cadastrar veículos, registrar manutenções e abastecimentos, associar motoristas aos veículos e gerar um relatório resumido da frota. Durante o desenvolvimento procurei organizar a aplicação utilizando classes para representar cada entidade do domínio e separar suas responsabilidades.

---

# Tecnologias utilizadas

- Python 3
- Biblioteca padrão `datetime`
- Programação Orientada a Objetos (POO)

---

# Estrutura do projeto

```
Sistema-de-frota-Python/
├── Projeto.py          # Aplicação principal
└── README.md
```

---

# Como pensei a solução

Optei por estruturar o projeto utilizando Programação Orientada a Objetos para representar melhor os elementos de uma gestão de frota.

Cada veículo possui suas próprias informações, além do histórico de manutenções, abastecimentos e motoristas vinculados. Para isso, criei uma classe `Veiculo`, responsável por armazenar esses dados.

Também criei uma classe `Motorista`, responsável por representar os condutores cadastrados, e uma classe `GestaoFrota`, que centraliza todas as operações do sistema, como cadastro de veículos, registros e geração de relatórios.

Essa separação torna o código mais organizado e facilita futuras evoluções do projeto.

---

# Funcionalidades implementadas

### Cadastro de veículos

Permite cadastrar um veículo informando:

- Modelo
- Marca
- Ano
- Placa
- VIN

Os veículos cadastrados ficam armazenados em memória durante a execução da aplicação.

---

### Registro de manutenções

Para cada veículo é possível registrar:

- Data da manutenção
- Serviço realizado
- Quilometragem
- Valor do serviço

Cada manutenção é armazenada no histórico do veículo.

---

### Registro de abastecimentos

Permite registrar:

- Data
- Quantidade de combustível abastecida
- Valor do abastecimento

Essas informações ficam vinculadas ao veículo correspondente.

---

### Cadastro de motoristas

É possível associar um ou mais motoristas a um veículo através do nome e número da licença.

---

### Relatório da frota

O sistema gera um relatório contendo:

- Veículos cadastrados
- Quantidade de manutenções realizadas
- Quantidade de abastecimentos registrados
- Quantidade de motoristas vinculados

---

# Como executar o projeto

## Pré-requisitos

- Python 3.10 ou superior

---

## Executando

Clone o repositório

```bash
git clone https://github.com/jebravim/Sistema-de-frota-Python.git
```

Entre na pasta

```bash
cd Sistema-de-frota-Python
```

Execute a aplicação

```bash
python Projeto.py
```

---

# Estrutura das classes

## Veiculo

Responsável por armazenar todas as informações relacionadas ao veículo, incluindo históricos de manutenção, abastecimentos e motoristas.

## Motorista

Representa um motorista cadastrado no sistema.

## GestaoFrota

Classe responsável por controlar toda a aplicação, concentrando as funcionalidades de cadastro, registros e geração de relatórios.

---

# Conceitos aplicados

Durante o desenvolvimento foram utilizados conceitos como:

- Programação Orientada a Objetos
- Encapsulamento
- Classes e Objetos
- Composição entre classes
- Manipulação de listas e dicionários
- Tratamento de exceções (`try/except`)
- Manipulação de datas utilizando `datetime`

---

# Limitações atuais

Como este projeto foi desenvolvido com foco no aprendizado de Programação Orientada a Objetos, algumas funcionalidades foram simplificadas.

Atualmente:

- Os dados ficam armazenados apenas em memória.
- Não existe autenticação de usuários.
- Não há persistência em banco de dados.
- O sistema funciona exclusivamente pelo terminal.

---

# Possíveis melhorias futuras

Algumas melhorias que poderiam ser implementadas em versões futuras:

- Persistência dos dados utilizando SQLite ou PostgreSQL
- Interface gráfica ou aplicação Web
- API REST utilizando Flask ou FastAPI
- Autenticação de usuários
- Relatórios em PDF
- Dashboard com indicadores da frota
- Pesquisa de veículos por placa ou modelo
- Histórico detalhado de manutenções e abastecimentos
- Testes automatizados
