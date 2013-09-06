To create the table for the taxonomy autocomplete field: 

<pre><code>CREATE TABLE ITIS_names AS SELECT a.tsn as tsn, a.completename as latin_name, b.vernacular_name as english_name, c.vernacular_name as french_name FROM longnames a LEFT JOIN (SELECT * FROM vernaculars WHERE language='English' OR language='unspecified') b ON (a.tsn=b.tsn) LEFT JOIN (SELECT * FROM vernaculars WHERE language='French') c ON (a.tsn=c.tsn) 
</code></pre>