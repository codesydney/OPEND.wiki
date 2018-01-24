## Source: https://github.com/minus34/census-loader<br/>

### **G-NAF and Admin Boundaries**<br/>
pg_restore -U postgres -C -d gnaf gnaf-201711.dmp<br/>
pg_restore -U postgres -C -d gnaf admin-bdys-201711.dmp<br/>

### **Census**<br/>
Note: Requires postgis
I just edited and used F:\census-loader\supporting-files\restore_census_schemas.bat
