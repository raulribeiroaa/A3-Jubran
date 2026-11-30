##### **---- CREATE TABLES -----**





CREATE TABLE enderecos (

&#x09;id\_endereco int (10) PRIMARY KEY AUTO\_INCREMENT,

&#x09;logradouro varchar (9) NOT NULL,

&#x09;numero varchar (4) NOT NULL CHECK (numero > 0), 

&#x20;       bairro varchar (40) NOT NULL

&#x09;

);



CREATE TABLE ocorrencias (

&#x20;   id\_ocorrencia INT PRIMARY KEY AUTO\_INCREMENT,

&#x20;   categoria TEXT (300) NOT NULL,

&#x20;   id\_endereco int,

&#x20;   data\_ocorrencia DATE NOT NULL,

&#x20;   horario TIME NOT NULL,

&#x20;   dia\_semana\_Oc varchar (20) NOT NULL,

&#x20;   descricao TEXT (300) DEFAULT 'nenhuma descricao',



&#x20;   FOREIGN KEY (id\_endereco) REFERENCES enderecos(id\_endereco)

);





