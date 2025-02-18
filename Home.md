<html>
<body>
<!--StartFragment--><html><head></head><body><h1>YAML i JSON: Documentació</h1>
<h2>Introducció</h2>
<p>YAML (YAML Ain't Markup Language) i JSON (JavaScript Object Notation) són formats de serialització de dades utilitzats per a l'intercanvi i emmagatzematge d'informació. Tots dos formats són molt utilitzats en configuracions, APIs i aplicacions modernes.</p>
<h2>JSON (JavaScript Object Notation)</h2>
<h3>Característiques</h3>
<ul>
<li>Basat en una estructura de clau-valor.</li>
<li>Sintaxi derivada de JavaScript, però compatible amb molts llenguatges.</li>
<li>Utilitza <code inline="">{}</code> per a objectes i <code inline="">[]</code> per a arrays.</li>
<li>Suporta tipus de dades com strings, nombres, booleans, arrays i objectes.</li>
<li>Línees separades per comes.</li>
</ul>
<h3>Exemple de JSON</h3>
<pre><code class="language-json">{
  "nom": "Maria",
  "edat": 30,
  "ciutat": "Barcelona",
  "hobbies": ["lectura", "càrrega", "pintura"]
}
</code></pre>
<h3>Avantatges</h3>
<ul>
<li>Lleuger i fàcil de processar.</li>
<li>Suport nadiu en JavaScript.</li>
<li>Amplament utilitzat en APIs REST.</li>
</ul>
<h3>Desavantatges</h3>
<ul>
<li>Menys llegible per a humans que YAML.</li>
<li>No suporta comentaris.</li>
</ul>
<h2>YAML (YAML Ain't Markup Language)</h2>
<h3>Característiques</h3>
<ul>
<li>Basat en una estructura d'indentació (espais o tabulacions).</li>
<li>Sintaxi més llegible per a humans.</li>
<li>Utilitza <code inline="">:</code> per a parells clau-valor i <code inline="">-</code> per a llistes.</li>
<li>Suporta tipus de dades similars a JSON.</li>
<li>Permet comentaris amb <code inline="">#</code>.</li>
</ul>
<h3>Exemple de YAML</h3>
<pre><code class="language-yaml">nom: Maria
edat: 30
ciutat: Barcelona
hobbies:
  - lectura
  - càrrega
  - pintura
</code></pre>
<h3>Avantatges</h3>
<ul>
<li>Més fàcil de llegir i escriure.</li>
<li>Accepta comentaris.</li>
<li>Ideal per a fitxers de configuració.</li>
</ul>
<h3>Desavantatges</h3>
<ul>
<li>Pot ser més lent de processar que JSON.</li>
<li>La indentació pot portar a errors si no es fa correctament.</li>
</ul>
<h2>Diferències Clau entre YAML i JSON</h2>

Característica | YAML | JSON
-- | -- | --
Llegibilitat | Alta | Mitjana
Suport per a comentaris | Sí | No
Compatibilitat | Amb molts llenguatges | Especialment amb JavaScript
Format | Espais i indentació | Clau-valor amb {} i []


<h2>Conclusió</h2>
<p>JSON i YAML són formats populars de serialització de dades. JSON és més adequat per a APIs i aplicacions web, mentre que YAML és ideal per a fitxers de configuració per la seva llegibilitat. L'elecció entre tots dos dependrà de les necessitats específiques del projecte.</p></body></html><!--EndFragment-->
</body>
</html>
