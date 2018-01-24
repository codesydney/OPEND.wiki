## Source: https://github.com/minus34/census-loader<br/>

### **G-NAF and Admin Boundaries**<br/>
pg_restore -U postgres -C -d gnaf gnaf-201711.dmp<br/>
pg_restore -U postgres -C -d gnaf admin-bdys-201711.dmp<br/>

### **Census**<br/>
pg_restore -U postgres -C -d census census_2016_data.dmp<br/>
pg_restore -U postgres -C -d census census_2016_web.dmp<br/>
pg_restore -U postgres -C -d census census_2016_bdys.dmp<br/>

