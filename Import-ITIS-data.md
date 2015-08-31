To create the table for the taxonomy autocomplete field: 

<pre><code postgresql>CREATE TABLE itis_names AS SELECT a.tsn, complete_name as latin_name, rank_name, parent_tsn, c.vernacular_name as english_name, d.vernacular_name as french_name FROM taxonomic_units a LEFT JOIN taxon_unit_types b ON a.rank_id=b.rank_id LEFT JOIN (SELECT * FROM vernaculars WHERE language='English' OR language='Unspecified') c ON a.tsn=c.tsn LEFT JOIN (SELECT * FROM vernaculars WHERE language='French') d ON a.tsn=d.tsn WHERE a.rank_id=b.rank_id and a.kingdom_id=b.kingdom_id
</code></pre>

<pre><code postgresql>
DELETE FROM itis_names USING itis_names inames WHERE itis_names.tsn=inames.tsn AND itis_names.english_name<inames.english_name
</code></pre>

<pre><code postgresql>
DELETE FROM itis_names USING itis_names inames WHERE itis_names.tsn=inames.tsn AND itis_names.french_name<inames.french_name
</code></pre>

<pre><code postgresql>
DELETE FROM itis_names USING (SELECT tsn, string_agg(english_name,',') as english_name FROM itis_names GROUP BY tsn) inames WHERE itis_names.tsn=inames.tsn AND itis_names.english_name<inames.english_name
</code></pre>