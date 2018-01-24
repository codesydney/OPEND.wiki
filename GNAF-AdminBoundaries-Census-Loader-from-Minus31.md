## Source: https://github.com/minus34/census-loader<br/>

### **G-NAF and Admin Boundaries**
pg_restore -U postgres -C -d opend gnaf-201711.dmp
pg_restore -U postgres -C -d opend admin-bdys-201711.dmp

### **G-NAF and Admin Boundaries**
pg_restore -U postgres -C -d opend census_2016_data.dmp
pg_restore -U postgres -C -d opend census_2016_web.dmp
pg_restore -U postgres -C -d opend census_2016_bdys.dmp

