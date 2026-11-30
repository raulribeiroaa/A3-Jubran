## **----- SELECTS -----**





##### // SELECT para conseguir número de ocorrências durante um intervalo de tempo específico em um bairro específico





SELECT 

&#x20;  COUNT(ocorrencias.id\_ocorrencia) AS numero\_ocorrencias,

&#x20;  enderecos.bairro AS bairro

FROM ocorrencias LEFT JOIN enderecos

&#x20;  ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE ocorrencias.data\_ocorrencia = '2026-11-25' 

&#x20;  AND (ocorrencias.horario BETWEEN ('08:00:00') AND ('08:30:00'))

&#x20;  AND bairro = 'Jardim Jaqueline'

GROUP BY enderecos.bairro;



##### 

##### // SELECT para obter número de ocorrências em cada bairro



SELECT 

&#x20;  COUNT(ocorrencias.id\_ocorrencia) AS numero\_ocorrencias,

&#x20;  enderecos.bairro AS bairro

FROM ocorrencias LEFT JOIN enderecos

&#x20;  ON ocorrencias.id\_endereco = enderecos.id\_endereco

&#x20;     

GROUP BY enderecos.bairro;

##### 

##### // SELECT para obter registros de ocorrências


SELECT ocorrencias.id\_ocorrencia AS id\_ocorrencia,

&#x20;      ocorrencias.categoria AS categoria,

&#x20;      ocorrencias.data\_ocorrencia AS data, 

&#x20;      ocorrencias.dia\_semana\_Oc AS dia\_da\_semana,

&#x20;      ocorrencias.horario AS horario,

&#x20;      enderecos.logradouro AS logradouro,

&#x20;      enderecos.bairro AS bairro

FROM ocorrencias LEFT JOIN enderecos ON ocorrencias.id\_endereco = enderecos.id\_endereco

ORDER BY ocorrencias.data\_ocorrencia ASC, ocorrencias.horario ASC, enderecos.bairro ASC;



##### // SELECT para obter ocorrências em um local específico durante um intervalo de datas como ANTES e DEPOIS de uma solução após um ano



SELECT ocorrencias.id\_ocorrencia AS id\_ocorrencia,

&#x20;      ocorrencias.categoria AS categoria,

&#x20;      ocorrencias.descricao AS descricao,

&#x20;      ocorrencias.data\_ocorrencia AS data, 

&#x20;      ocorrencias.dia\_semana\_Oc AS dia\_da\_semana,

&#x20;      ocorrencias.horario AS horario,

&#x20;      enderecos.logradouro AS logradouro,

&#x20;      enderecos.bairro AS bairro

FROM ocorrencias INNER JOIN enderecos

&#x20;  ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE ocorrencias.id\_endereco = '2'

AND (	

&#x09;ocorrencias.data\_ocorrencia BETWEEN '2025-09-01' AND '2025-10-30'

&#x09; OR

&#x09;ocorrencias.data\_ocorrencia BETWEEN '2026-09-01' AND '2026-10-30'

)

ORDER BY enderecos.bairro ASC, ocorrencias.horario ASC, ocorrencias.data\_ocorrencia ASC		


##### 

##### // SELECT para obter dados organizados por descrição e horário check



SELECT 

&#x09;ocorrencias.categoria, 

&#x09;ocorrencias.descricao,

&#x09;ocorrencias.data\_ocorrencia, 

&#x09;ocorrencias.dia\_semana\_Oc, 

&#x09;ocorrencias.horario, 

&#x09;enderecos.bairro

FROM ocorrencias LEFT JOIN enderecos 

&#x20;    ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE ocorrencias.descricao IN ('Ultrapassagem de carro que resultou em acidente')

AND (horario BETWEEN '07:20:00' AND '08:50:00')

ORDER BY categoria ASC, data\_ocorrencia ASC, horario ASC


##### // SELECT para obter dados organizados por bairro



SELECT 

&#x20;      ocorrencias.id\_ocorrencia AS id\_ocorrencia,

&#x20;      ocorrencias.categoria AS categoria,

&#x20;      ocorrencias.descricao AS descricao,

&#x20;      ocorrencias.data\_ocorrencia AS data, 

&#x20;      ocorrencias.dia\_semana\_Oc AS dia\_da\_semana,

&#x20;      ocorrencias.horario AS horario,

&#x20;      enderecos.logradouro AS logradouro,

&#x20;      enderecos.bairro AS bairro

FROM ocorrencias INNER JOIN enderecos

&#x09;ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE enderecos.bairro = 'Jardim Colombia'

ORDER BY categoria ASC, data\_ocorrencia ASC, horario ASC



##### // SELECT para obter dados por dia da semana



SELECT ocorrencias.id\_ocorrencia AS id\_ocorrencia,

&#x20;      ocorrencias.categoria AS categoria,

&#x20;      ocorrencias.data\_ocorrencia AS data, 

&#x20;      ocorrencias.dia\_semana\_Oc AS dia\_da\_semana,

&#x20;      ocorrencias.horario AS horario,

&#x20;      enderecos.logradouro AS logradouro,

&#x20;      enderecos.bairro AS bairro

FROM ocorrencias INNER JOIN enderecos

&#x09;ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE dia\_semana\_Oc = 'Segunda-Feira'

ORDER BY data\_ocorrencia ASC, horario ASC



##### 

##### // SELECT para obter dados durante a semana



SELECT ocorrencias.id\_ocorrencia AS id\_ocorrencia,

&#x20;      ocorrencias.categoria AS categoria,

&#x20;      ocorrencias.data\_ocorrencia AS data,

&#x20;      ocorrencias.dia\_semana\_Oc AS dia\_da\_semana,

&#x20;      ocorrencias.horario AS horario,

&#x20;      enderecos.logradouro AS logradouro,

&#x20;      enderecos.bairro AS bairro

FROM ocorrencias INNER JOIN enderecos

&#x09;ON ocorrencias.id\_endereco = enderecos.id\_endereco

WHERE dia\_semana\_Oc LIKE '%-Feira'

ORDER BY data\_ocorrencia ASC, horario ASC



##### 

##### //SELECT para contar ocorrencias durante a semana



SELECT

&#x09;COUNT(id\_ocorrencia) AS ocorrencias\_na\_semana

FROM ocorrencias 

WHERE dia\_semana\_Oc LIKE '%-Feira'

&#x20;  


##### 

##### //SELECT para contar ocorrencias durante sábado e domingo



SELECT

&#x09;COUNT(id\_ocorrencia) AS ocorrencias\_sabadoEdomingo

FROM ocorrencias

WHERE dia\_semana\_Oc IN ('Sabado', 'Domingo')
