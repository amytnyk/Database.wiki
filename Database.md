Usage:
```python
from core.databases.utils.columns import Column, UniqueColumn
from core.databases.in_memory_database.database import Database
from core.trees.red_black_tree import RedBlackTree

database = Database(RedBlackTree, "database.db")
database.make_table("students", [
    UniqueColumn("name", "str"),
    UniqueColumn("surname", "str"),
    Column("birth_year", "int")
])
```

At least one column should be unique. Note, that if there are two unique columns, the index key is tuple (column1, column2)

To insert into database:
```python
students = database.get_table("students")
students.insert("Oleksii", "Mytnyk", 2004)
students.insert("Bohdan", "Pelekh", 2003)

# Will be rewritten
students.insert("Oleksii", "Mytnyk", 2005)
```

Select operation:
```python
for name, surname in students.select("name", "birth_year"):
     print(name, surname)
```

Select with condition:
```python
for name, birth_year in students.select_where("or(less(2000, birth_year), equals(surname, \'Peleh\')", "name", "birth_year"):
     print(name, birth_year)
```

Delete operation:
```python
students.delete("equals(name, \'Alex\')")
```

 