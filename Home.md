Welcome to the iggybase wiki!

iggybase is a general database frontend. First, we are rolling it out as Laboratory Information Management System (LIMS). The labs scheduled are a helium and protein ordering labs, a sequencing lab, a proteomics lab, and a small molecule mass spec lab. 

Some Tips:

SQLalchemy - Print Tables In Database (Show Tables)
from sqlalchemy import create_engine, Table, MetaData

engine = create_engine('mysql+mysqldb://username:password@111.111.111.111/databaseName')
metadata = MetaData(bind=engine)
metadata.reflect(engine)
print metadata.tables.keys()

You could also use that for looping through a list of the tables in the database.
