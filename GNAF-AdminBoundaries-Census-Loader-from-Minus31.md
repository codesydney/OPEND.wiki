## Source: https://github.com/minus34/census-loader<br/>

### **G-NAF and Admin Boundaries**<br/>
pg_restore -U postgres -C -d gnaf gnaf-201711.dmp<br/>
pg_restore -U postgres -C -d gnaf admin-bdys-201711.dmp<br/>

### **Census**<br/>
Note: Requires postgres 9.6 and postgis 2.4.2<br/>

Run the following using pgadmin<br/>
"CREATE EXTENSION postgis;"<br/>
"CREATE EXTENSION postgis_topology;"<br/>

I just used pg-restore lines from F:\census-loader\supporting-files\restore_census_schemas.bat
