To create the table for the taxonomy autocomplete field: 

<pre><code postgresql>CREATE TABLE itis_names AS SELECT a.tsn, complete_name as latin_name, rank_name, parent_tsn, c.vernacular_name as english_name, d.vernacular_name as french_name FROM taxonomic_units a LEFT JOIN taxon_unit_types b ON a.rank_id=b.rank_id LEFT JOIN (SELECT * FROM vernaculars WHERE language='English' OR language='Unspecified' LIMIT 1) c ON a.tsn=c.tsn LEFT JOIN (SELECT * FROM vernaculars WHERE language='French' LIMIT 1) d ON a.tsn=d.tsn WHERE a.rank_id=b.rank_id and a.kingdom_id=b.kingdom_id
</code></pre>