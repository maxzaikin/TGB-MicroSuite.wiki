When using the ORM module, database tables are defined in the application as
Python classes. The application must create a parent class for all these classes,
where settings that are common to all the tables can be configured. This parent
class, which SQLAlchemy calls the declarative base class, is often named
Model, or in some cases Base. The collection of subclasses of the Model class
represent the structure or schema of the database, and are generally referred to as
the "models" of the application.

The Model class must inherit from SQLAlchemy's DeclarativeBase class. Here
is an updated version of db.py that defines Model as an empty class, without any
custom settings

(c) SQLAlchemy2 in Practice by Miguel Grinberg