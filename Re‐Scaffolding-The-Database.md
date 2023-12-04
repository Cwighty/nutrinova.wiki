# Change the DB 
  - Go into nutrinova-db/init-scripts/A_schema.sql and update the script with the desired changes. 
    - Make sure you have the Foreign Keys correct. 
    - All tables should have a primary Key.
    - Check logical ordering of tables so they are referenced order.
# Rebuild Database
  - Destory the volumes and rebuild the database fixing any errors that it throws. 
  - Repeat in tell database builds without error
# Once Database Built 
  - Run this command in the nutrinova-api to rescaffold the database
  - Fix any errors/warnings from the scaffold command
### Nerds
```bash
  dotnet ef dbcontext scaffold "Host=nutrinova-db;Port=5432;Database=nutrinovadb;Username=admin;Password=Pleasegivemecoke!" Npgsql.EntityFrameworkCore.PostgreSQL --project ./NutrinovaData/ -c NutrinovaDbContext --context-dir ./ -o Entities -f --no-onconfiguring
```

### Chads
``` bash
dotnet ef dbcontext scaffold "Host=localhost;Port=5432;Database=nutrinovadb;Username=admin;Password=Pleasegivemecoke!" Npgsql.EntityFrameworkCore.PostgreSQL --project ./NutrinovaData/ -c NutrinovaDbContext --context-dir ./ -o Entities -f --no-onconfiguring
```
  - Double Check to make sure no sensitives information is exposed