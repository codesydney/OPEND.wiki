1. Create the table manually.<br/>
2. COPY nsw_addresses FROM 'F:/OPEND/rawgnafaddresses' (DELIMITER '|');<br/>
3. Create Indices.
CREATE INDEX address_index
ON nsw_addresses (address);