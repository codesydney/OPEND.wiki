Instructions from Bin Liu 

I find a way to improve the performance. Now it take less than 500 ms the search "UNIT 1 1 BURKE ROAD CRONULLA".<br /> 
Step 1: alter table nsw_addresses add column tsv_address tsvector;<br /> 
Step 2: update nsw_addresses set tsv_address = to_tsvector(address);<br /> 
Step 3: create index ix_nsw_addresses_tsv_address on nsw_addresses using gin(tsv_address);<br /> 
Step4: select * from nsw_addresses where tsv_address @@ plainto_tsquery('UNIT 1 1 BURKE ROAD CRONULLA') limit 100;<br /> 
Step 1 adds a new column. Step 2 added to_tsvector value of address to it. (This step will take several minutes.) Step 
 3 creates a new gin index in this new column. Step 4 use @@ to do search in a tsvector column.


    sql = text("SELECT nsw_addresses.address from nsw_addresses where tsv_address @@ plainto_tsquery(:x) limit 5")
