# Database
The database is conceived using a relational schema approach, which specify the interactions between the app ressources. This schema is then transformed into a database infrastructure using the Django ORM.

## Relational model
The relational model is used to implement the models in the Django ORM. The schema is done using Visio.
<p align="center">
  <img src="img/DB_relational_schema.png" />
<br>Relational model
</p>

There are three tables : Three entities and three lookup tables for the relationships. The "own" relationship, beeing a 1->n, is directly integrated to the bet as a foreign key to the user. The ID and timestamps are not specified, as they were managed by Laravel during the previous project and Django probably offers the same possibilities.