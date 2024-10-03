
# 1. OBJETIVO

Listagem de requisitos do Hackathon apresentado à Faculdade de Informática e Administração Paulista como parte das exigências do Curso de Pós-graduação de Arquitetura de Sistemas .NET com Azure.


# 2. FUNDAMENTAÇÃO TEÓRICA

## 2.1. ESTRUTURA DO PROJETO

O projeto é dividido em duas interfaces de programação de aplicação (APIs), são elas:
* Cadastro: responsável por cadastrar e autenticar o usuário;
* Agendamento: possibilita o agendamento de consultas e marcação de disponibilidade de médicos.

## 2.2. API DE CADASTRO

**Essa API cobre os requisitos funcionais número 1, 4 do documento de requisitos fornecido pela FIAP.**

No cadastro optou-se  por fazer dois _endpoints_, um para cadastro médico e outro para cadastro de pacientes, foi convencionado que o _front_ iria acionar cada um deles usando telas distintas. 
É importante haver a separação entre esses dois tipos de cadastro porque no __login__ tanto o paciente quanto o médico acessam usando e-mail e senha e em um quadro onde o médico também é paciente ele poderia fazer ambos os registros usando os mesmos dados.

### 2.2.1. PARÂMETROS DE ENTRADA

Cadastro do Médico:
* string CPF;
* string EMail;
* string Senha;
* string CRM (é um número de 6 dígitos mais sigla do estado).

Cadastro do Paciente:
* string CPF;
* string EMail;
* string Senha;

Os campos de "CPF" foram criados como sendo _strings_ porque será hexadecimal em um futuro próximo.

### 2.2.2. REQUISITOS FUNCIONAIS

Os seguintes requisitos funcionais foram levantados:
* 
No caso da senha salvar criptografado, não pede no documento, mas pode ser interessante ter

Validações:

(no documento da FIAP não pede isso, mas acho bom ter).

-Validar CPF válido e não nulo e se ele ainda não se encontra cadastrado;
-validar no e-mail se ele não é nulo e se é composto por "[caracteres]@[caracteres]" e se tem no máximo o tamanho que pode ser colocado no banco de dados (225);
-Validar a senha (não nula) cadastrada que deve conter 6 caracteres no total: números, letras e caracteres especiais;
-Validar se tem pelo menos um dígito e no máximo 6 (talvez tenha zero à esquerda, tipo CRM 007834).



No documento da FIAP não específica ter alteração cadastral nem poder deletar o cadastro, então imagino que não precisa fazer, a menos que dê tempo



Banco de dados:
Salvar na tabela TB_CADASTRO onde terá os seguintes campos:
ID_CPF (varchar(25) NOT NULL PRIMARY KEY; o (25) é porque o CPF pode ser estrangeiro);
TP_CLIENTE (char NOT NULL, pode ser "M" de médico ou "P" paciente);
NM_EMAIL (VARCHAR(225) NOT NULL);
NM_SENHA (VARCHAR(100) NOT NULL, o (100) é porque vai estar vindo como hash);
ID_CRM (number (6); esse campo pode ser nulo porque o paciente não tem CRM).


Talvez possa ser feita nessa API o GET para pegar informações de um usuário (porque depois tem consulta no médico para ver disponibilidade


Autenticação:

Essa API cobre os requisitos funcionais número 2, 5

Dois endpoints, considera-se que seja feito no front o login por lugares diferentes para médico e usuário porque um médico pode ser cliente também e estar usando em ambos os cadastros o mesmo e-mail e a mesma senha.

entrada de ambos endpoints:
-string EMail;
-string Senha;

Só puxar do banco o que está gravado na TB_CADASTRO no campo NM_SENHA e comparar, a diferença é que na hora da busca o TP_CLIENTE é "M" de médico ou "P" paciente.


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