##### \----- TRIGGERS -----



DELIMITER //



CREATE TRIGGER atualizar\_dia\_ocorrencia\_insert

BEFORE INSERT ON ocorrencias

FOR EACH ROW

BEGIN

&#x20;SET NEW.dia\_semana\_Oc = DAYNAME(NEW.data\_ocorrencia);

END //



CREATE TRIGGER atualizar\_dia\_ocorrencia\_update

BEFORE UPDATE ON ocorrencias

FOR EACH ROW

BEGIN

SET NEW.dia\_semana\_Oc = DAYNAME(NEW.data\_ocorrencia);

END //

DELIMITER ;