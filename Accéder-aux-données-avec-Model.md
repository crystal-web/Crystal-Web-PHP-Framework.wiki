Crystal-Web Framework étant basé sur le design pattern MVC (la je vais me faire tapé sur les doigts)... 
Il est de faite que nous n'accédons pas à la base de donnée depuis le Controller, mais à travers un Model, qui s'occupera d'accéder à la base de donnée et plus encore.

En réalité, il ne devrait pas avoir grand chose dans le Controller, mais vous vous rendrez vite compte que cela n'est pas chose simple.

### Comment fonctionne Model ?
Alors la, vous avez un panel de possibilité, ceci afin de permettre de réalisé vos requêtes en tout simplicité.

### Méthode Standard
#### Méthode public 
* validates($data, $validaterules = 'validate') Permet de valider des données.
* find($req = array(), $fetch = PDO::FETCH_OBJ) Permet de récupérer plusieurs enregistrements.
* findFirst($req = array()) Alias de find permettant de retrouver le premier enregistrement
* count($conditions = false) Permet de compté les entré d'une table
* findList($req = array()) Permet de récupérer un tableau indexé par primaryKey et avec name pour valeur. ATTENTION: prototype 
* delete($primaryKey) Permet de supprimer un enregistrement. (n'oubliez pas de définir Model->primaryKey)
* save($data) Permet de sauvegarder des données.
* query($sql, $fetch = false) Permet d'exécute une requête SQL.
* getLastInsertId() Retourne le dernier ID après un insert.
* getLastRequest() Retourne la dernière requête.
* getTableAlias() Retourne l'alias de la table.
* setTable($table, $noPrefix = false) Permet de définir la table.
* getTable() Retourne la table courante.
* renameTable() Permet de renomé une table.

#### Méthode protected 
* setLastRequest($lastRequest) Dernière action SQL 

### Méthode Fluent ou Factory
#### Le chaînage de requête
Pour utiliser cette méthode, il faut créer un Model qui étant SQLFluent et non Model.
Bien que votre Model n’étend pas Model directement, vous pouvez utiliser les méthodes de Model. Oui, SQLFluent étend Model ;-) 

#### Fonctions
* select($where_fields) Permet de définir les champs/colonnes désirer. ndlr: Si défini, optimise la requête.
* from($where_Table, $prefixed = false) Permet de définir la table et son préfixe.
* where($conditions) Permet de définir la conditions.
* order($orderedby) Permet de définir l'ordre.
* limit($limit) Permet de définir la limite.
* join($table, $conditions) Permet de faire une jointure.
* execute($getAll=true) Exécute la requête préparé.

### Comment écrire une requête ?
#### Exemple simple
On recherche l'id 18 dans la table 'mon' 
Si il y a une réponse, la méthode renvois un tableau qui contient un objet de type stdClass, sinon false
```php
<?php
$monModel = new monModel();
$maReponse = $monModel->find(array(
   'fields' => 'username, last_activity',
   'conditions' => array('id' => 18)
));
?>
```
Ici, inutile d'aller chercher une liste de réponse, a moins que vous aillez plusieurs id = 18, se qui serai embêtant ^^
En remplaçant $monModel->find par $monModel->findFirst le retour sera un objet ou false

Cette méthode peut aussi s'écrire:
```php
<?php
$monModel = new monModel();
$maReponse = $monModel->select('username, last_activity')->where(array('id' => 18));
?>
```
ndlr: il faut pour cela que monModel étend SQLFluent

#### Et les jointures ?
Ici, rien de compliqué, enfin, ça le deviendra si vous avez beaucoup de jointure et je n'y peut rien ^^ 
```php
<?php
$monModel = new monModel();
$maReponse = $monModel->find(array(
   'fields' => 'username, last_activity',
   'conditions' => array('id' => 18),
   'join' => array(
      __SQL . '_maJointure AS mj' => 'mj.jid = mon.id',
      __SQL . '_maSecondeJointure AS mj2' => 'mj2.jid = mj.relation',
   )
));
?>
```
ou 

```php
<?php
$monModel = new monModel();
$maReponse = $monModel
   ->select('username, last_activity')
   ->where(array('id' => 18))
   ->join(array(
      __SQL . '_maJointure AS mj' => 'mj.jid = mon.id',
      __SQL . '_maSecondeJointure AS mj2' => 'mj2.jid = mj.relation'
   ));
?>
```


