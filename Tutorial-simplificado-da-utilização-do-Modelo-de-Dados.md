## **Tutorial:**
* Se quiser criar um JSON terá de usar "JsonElement", ou seja, "JsonObject", "JsonArray", "JsonString", "JsonNumber", "JsonBoolean" e "JsonNull". Terá de definir os valores de cada "JsonElement" criando instâncias dos mesmos (e.g "JsonNull(null)", JsonString("String"), etc) e utilizando o método "setProperty"("JsonObject.setProperty("Key",JsonNull(null))") da classe "JsonObject" para fazer as associações e definir as "keys" que achar melhor;
* Caso queira varrer todos os constituintes do JSON poderá e deverá o usar o padrão de desenhos dos visitantes;
* Caso queira serializar o seu JSON ("JsonElement") para texto, terá apenas de utilizar o método "passJsonElementToTextual";
* Caso queira obter a "key" de um "JsonElement" pronta para a serialização poderá e deverá usar o método "keyToShow" do "JsonElement";
* Caso queira obter todos os valores das "JsonStrings" presentes num JSON("JsonElement") poderá e deverá utilizar o método "findAllStrings";
* Caso queira uma lista com todas as "JsonObject", num certo "JsonElement", que tenham uma certa "JsonString" com um certo valor, deverá e poderá utilizar o método "findJsonObjectWithSpecificString";
* Caso queira obter um JSON("JsonElement") que represente uma dada "dataclass" poderá e deverá usar o método "getJSON".