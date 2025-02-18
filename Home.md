# YAML i JSON
## YAML

### Descripició
L'acrònim recursiu YAML significa IAML Ain't Markup Language. Aquest llenguatge està dissenyat tenint en compte la flexibilitat i l'accessibilitat, de manera que és fàcil d'entendre i llegible per a l'ésser humà. YAML treballa amb tots els llenguatges de programació moderns i s'utilitza àmpliament en la persistència de dades, missatgeria a Internet, compartició de dades en cada idioma i molts altres llocs. Els arxius YAML tenen l'extensió .yaml o .yml.
Els fitxers YAML tenen una estructura fàcil de llegir però amb una estructura molt estricte basada en l'ús de la indentació amb espais (sense l'ús de tabuladors). Les versións actuals del llenguatge son 1.0, 1.1 i 1.2.
Web de documentación(https://yaml.org/spec/1.2.2/)

### Característiques

YAML va ser creat sota la creença que totes les dades poden ser representats adequadament com a combinacions de llistes, hashes (mapatges) i dades escalars (valors simples). La sintaxi és relativament senzilla i va ser dissenyada tenint en compte que fora molt llegible però que alhora fora fàcilment *mapeable als tipus de dades més comunes en la majoria dels llenguatges d'alt nivell. A més, YAML utilitza una notació basada en la sagnia i/o un conjunt de caràcters *Sigil distints dels que s'usen en XML, fent que siga fàcil compondre els dos llenguatges.
- Els continguts en YAML es descriuen utilitzant el conjunt de caràcters imprimibles de Unicode, bé en UTF-8 o UTF-16.
- L'estructura del document es denota *indentando amb espais en blanc; no obstant això no es permet l'ús de caràcters de tabulació per a sagnar.
- Els membres de les llistes es denoten encapçalats per un guió ( - ) amb un membre per cada línia, o bé entre claudàtors ( [ ] ) i separats per coma espai ( , ).
- Els vectors associatius es representen usant els dos punts seguits per un espai. en la forma "clau: valor", bé un per línia o entre claus ( { } ) i separats per coma seguida d'espai ( , ).

### Eixemples

**Sequence of Scalars**
```
- Mark McGwire
- Sammy Sosa
- Ken Griffey
```
**Mapping Scalars to Scalars**
```
hr:  65    # Home runs
avg: 0.278 # Batting average
rbi: 147   # Runs Batted In
```

## JSON

### Descripció
JSON (JavaScript Object Notation) és un format lleuger d'intercanvi de dades. És fàcil de llegir i escriure per als humans. És fàcil d'analitzar i generar per a les màquines. Es basa en un subconjunt de l'estàndard de llenguatge de programació JavaScript ECMA-262, 3a edició, desembre de 1999. JSON és un format de text que és completament independent del llenguatge, però utilitza convencions que són familiars per als programadors de la família de llenguatges C, inclosos C, C++, C#, Java, JavaScript, Perl, Python i molts altres. Estes propietats fan de JSON un llenguatge ideal per a l'intercanvi de dades.

JSON es basa en dos estructures:

Una col·lecció de parells de nom/valor. En diversos llenguatges, això es materialitza com un objecte , un registre, una estructura, un diccionari, una taula *hash, una llista amb claus o una matriu associativa.
Una llista ordenada de valors. En la majoria dels llenguatges, això es realitza com una matriu , un vector, una llista o una seqüència.
Es tracta d'estructures de dades universals. Pràcticament tots els llenguatges de programació moderns les admeten d'una forma o una altra. Té sentit que un format de dades que siga intercanviable amb els llenguatges de programació també es base en estes estructures.
Web de documentació(https://www.json.org/json-es.html)

### Característiques

- Un objecte és un conjunt desordenat de parells nomene/valor. Un objecte comença amb { clau esquerra i acaba amb } clau dreta . Cada nom va seguit de : dos punts i els parells nom/valor estan separats per , coma .
- Una matriu és una col·lecció ordenada de valors. Una matriu comença amb [ claudàtor esquerre i acaba amb ] claudàtor dret . Els valors se separen amb , coma .
- Un valor pot ser una cadena entre cometes dobles, un número , veritable , fals o nul , un objecte o una matriu . Estes estructures poden estar niades.
- Una cadena és una seqüència de zero o més caràcters *Unicode, tancats entre cometes dobles i utilitzant barres invertides com a fuita. Un caràcter es representa com una cadena d'un sol caràcter. Una cadena és molt similar a una cadena de C o Java.
- Un número és molt semblant a un número C o Java, excepte que no s'utilitzen els formats octal i hexadecimal.
- Es poden inserir espais en blanc entre qualsevol parell de *tokens, amb l'excepció d'alguns detalls de codificació, que descriuen completament el llenguatge.

### Eixemples

**Menu**
```
{
    "menu": {
        "id": "file",
        "value": "File",
        "popup": {
            "menuitems": [
                {
                    "value": "New", "onclick": "CreateNewDoc()"
                },{
                    "value": "Open", "onclick": "OpenDoc()"
                },{
                    "value": "Close", "onclick": "CloseDoc()"
                }
            ]
        }
    }
}
```
