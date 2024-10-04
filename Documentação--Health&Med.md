# FACULDADE DE INFORMÁTICA E ADMINISTRAÇÃO PAULISTA

# Projeto: Health&Med

# Integrantes

JULIO DA SILVA CRUZ – RM352759

JULIANO RONCOLETTA VERONEZ - RM352758

ERICK MOLIZANE ALMEIDA MOTTA – RM352724

# 1. OBJETIVO

Listagem de requisitos do Hackathon apresentado à Faculdade de Informática e Administração Paulista como parte das exigências do Curso de Pós-graduação de Arquitetura de Sistemas .NET com Azure.


# 2. FUNDAMENTAÇÃO TEÓRICA

## 2.1. ESTRUTURA DO PROJETO

O projeto é dividido em duas interfaces de programação de aplicação (APIs), são elas:
* Cadastro: responsável por cadastrar e autenticar o usuário;
* Agendamento: possibilita o agendamento de consultas e marcação de disponibilidade de médicos.

## 2.2. Casos de uso
Cadastrar médico:
O médico se cadastra no sistema.

![image](https://github.com/user-attachments/assets/ce41b41a-5847-4287-82d4-ac70cac52b25)


Cadastrar paciente:
O paciente se cadastra no sistema.

![image](https://github.com/user-attachments/assets/5d7fe949-9352-40d0-82e8-2d7ee3dff668)


Alterar horários de disponibilidade médica:
O médico ao efetuar login poderá alterar seus horários, acrescentando ou removendo horários, caso haja clientes com consultas marcadas o horário não poderá ser deletado.

![image](https://github.com/user-attachments/assets/9a6e265e-7151-4fb9-b20c-594c263f9f1f)


Agendar consulta:
O paciente ao efetuar login poderá consultar os médicos cadastrados, em seguida pesquisar os horários disponíveis de consulta do médico escolhido e agendar, o respectivo médico será informado sobre o agendamento através de um e-mail enviado pelo sistema.

![image](https://github.com/user-attachments/assets/e51cb5d8-cdd6-40e2-8c8f-78a7f898184d)


## 2.3. API CADASTRO

**Essa API cobre os requisitos funcionais número 1, 2, 4 e 5 do documento de requisitos funcionais e  fornecido pela FIAP.**

No cadastro e autenticação optou-se por criar dois _endpoints_, um para cadastro médico e outro para cadastro de pacientes, foi convencionado que o _front_ iria acionar cada um deles usando telas distintas. 
É importante haver a separação entre esses dois tipos de cadastro porque no __login__ tanto o paciente quanto o médico acessam usando e-mail e senha e em um quadro onde o médico também é paciente ele poderia fazer ambos os registros usando os mesmos dados.

A API segue o modelo de código limpo para melhor organização e para facilitar modificações futuras, tendo em vista que no momento o objetivo é criar um MVP.

### 2.3.1. Parâmetros de entrada

Existem no total quatro _endpoints_, sendo divididos em duas _controllers_, uma dedicada ao cadastro e autenticação de médicos e outra de pacientes, em ambos os casos a autenticação recebe os mesmos parâmetros de entrada.

Cadastro do Médico:
* string Cpf;
* string Email;
* string nome;
* string Senha;
* string SenhaConfirmacao;
* string Crm;
* string CrmEstado.

Cadastro do Paciente:
* string CPF;
* string Email;
* string Nome;
* string Senha;
* string SenhaConfirmacao.

Autenticação:
* string EMail;
* string Senha.

### 2.3.2. Requisitos funcionais

Os seguintes requisitos funcionais foram levantados:
* Criptografar senha para salvar;
* Campos "CPF" sendo _strings_ para se adequar ao formato hexadecimal que será necessário em um futuro próximo;
* Validar se o CPF está no formato correto;
* Validar se o e-mail registrado é composto por "[caracteres]@[caracteres]";
* Validar a senha cadastrada que deve conter 6 caracteres no total (números, letras e caracteres especiais);
* Validar se o CRM está no formato correto;
* O médico deverá poder se cadastrar preenchendo os campos obrigatórios: Nome, CPF, Número CRM, E-mail e Senha;
* O paciente poderá se cadastrar preenchendo os campos Nome, CPF, E- mail e Senha;
* O sistema deve permitir que o médico faça login usando o e-mail e uma senha;
* O sistema deve permitir que o paciente faça login usando E-mail e Senha.

### 2.3.3. Requisitos não funcionais

* Gerar registros de eventos (LOGs);
* Testes unitários utilizando a biblioteca XUnit;
* Cobertura mínima de testes de trinta por cento;
* Banco de dados PostGreSQL;
* .NET 8;
* Arquitetura limpa.

### 2.3.4. Banco de dados

Tabela TB_CADASTRO_MEDICO:

* ID_CPF (varchar(25) NOT NULL PRIMARY KEY); 
* NM_EMAIL (VARCHAR(225) NOT NULL);
* NM_NOME (VARCHAR(150) NOT NULL);
* NM_SENHA (VARCHAR(100) NOT NULL);
* ID_CRM (number (6) NOT NULL);
* ID_CRM_ESTADO (varchar(2) NOT NULL).

Tabela TB_CADASTRO_PACIENTE:

* ID_CPF (varchar(25) NOT NULL PRIMARY KEY); 
* NM_NOME (VARCHAR(150) NOT NULL);
* NM_EMAIL (VARCHAR(225) NOT NULL);
* NM_SENHA (VARCHAR(100) NOT NULL);

Os campos "ID_CPF" foi criado com "varchar(25)" para poder comportar CPFs estrangeiros caso seja necessário.
Os campos "NM_SENHA" foi criado com "VARCHAR(100)" para se adequar à senha criptografada.
















## 2.3. ESTRUTURA DO PROJETO
De uma forma geral o sistema como um todo segue alguns requisitos não funcionais, são eles:

· Gerar registros de eventos (LOGs);

· Utilizar a biblioteca Serilog para registrar LOGs do sistema;

· Testes unitários utilizando a biblioteca XUnit;

· Cobertura mínima de testes de trinta por cento;

· Banco de dados PostGreSQL;

· .NET 8;

· Utilização de containers;

· Arquitetura Hexagonal para as APIs;

· Teste de carga utilizando K6 para as APIs.




2.2. API BOLSA DE VALOR

Com o objetivo de coletar dados das ações do banco de dados e realizar transações, esta aplicação foi desenvolvida com foco na lógica.

Na sequência são listados seus respectivos requisitos funcionais:

· Listagem de dados de ações através do respectivo código de identificação;

· Efetuar transações de compra de ações;

· Possibilitar a venda de ações;

· Favoritar ações.



2.3. API IDENTIDADE

Responsável pela autenticação e autorização de usuários,

Requisitos funcionais:

· Mecanismo de refreshtoken que permite autenticar o usuário sem a necessidade de realizar login novamente;

· Possibilitar criar credenciais de usuários;

· Possibilitar a autenticação de usuários a partir de CPF e senha;

· Possibilitar que usuários com determinada autorização possam adicionar autorizações a outros.

· A senha deve ser aceita somente se conter caractere especial, número, letra maiúscula, letra minúscula e no mínimo oito caracteres;

· Disponibilização de chaves públicas.


Requisitos não funcionais

· Utilização de chave assíncrona;

· JSON Web Token (JWT) para gerar access token;

· Padrão de criptografia com base em chave assíncrona;

· Utilização da biblioteca Microsoft Identity para gerenciar autenticação e autorização.



2.4. Homebroker

Interface gráfica para interação do usuário, sendo uma forma simples de utilizar o sistema.

Requisitos funcionais

· Login;

· Venda de ação

· Compra de ação;

· Favoritar ações;

· Listagem de ações;


Requisitos não funcionais:

· Framework Angular;

· Interface de simples utilização;

· Menu lateral para facilitar navegação;

· Arquitetura Single Page Application (SPA).