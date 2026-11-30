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



CREATE TRIGGER atualizar\_dia\_registro\_insert

BEFORE INSERT ON registro\_transito

FOR EACH ROW

BEGIN

&#x20;SET NEW.dia\_semana\_Reg = DAYNAME(NEW.data\_registro);

END //



CREATE TRIGGER atualizar\_dia\_registro\_update

BEFORE UPDATE ON registro\_transito

FOR EACH ROW

BEGIN

SET NEW.dia\_semana\_Reg = DAYNAME(NEW.data\_registro);

END //

DELIMITER ;



