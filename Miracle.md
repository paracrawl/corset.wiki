Give `miracle.py` a small input corpus, mono or parallel, and get a larger amount of similar sentences specially selected from Paracrawl corpora just for you!

## Content
- [Usage](#usage)
- [Configuration](#configuration)
- [Algorithm overview](#algorithm-overview)
  * [ngrammer](#ngrammer)
  * [Grouping](#grouping)
  * [Querying solr](#querying-solr)
- [Similarity measure](#similarity-measure)
- [Example](#example)
  * [Config file](#config-file)
  * [Input file](#input-file)
  * [Command run](#command-run)
  * [Output file](#output-file)
- [About the name](#about-the-name)

## Usage

```
python3.7 miracle.py --help
usage: miracle.py [-h] [-q] [--debug] [--logfile LOGFILE] [-v] config

positional arguments:
  config             Config yaml file

optional arguments:
  -h, --help         show this help message and exit

Logging:
  -q, --quiet        Silent logging mode (default: False)
  --debug            Debug logging mode (default: False)
  --logfile LOGFILE  Store log to a file (default: <_io.TextIOWrapper
                     name='<stderr>' mode='w' encoding='UTF-8'>)
  -v, --version      Show version of this script and exit
```


## Configuration

`miracle.py` reads the configuration from a  `.yaml` file, keys being the following:

* `input`: Input file. One sentence per line (tab-separated in case it's parallel text)
* `output`: Output file.
* `sents`: Amount of sentences to be collected for the output file.
* `collection`: Solr collection to be queried for sentences.
* `lang`: First language in the input file; also, first language in the Solr collection.
* `side`: Side (`src` or `trg`) in which `lang` is located in `collection`.
* `lang2`: Second language in the input file (if available); also, second language in the Solr collection.
* `side2`: Side (`src` or `trg`) in which `lang2` is located in `collection`.
* `isparallel`: `True` if `input` is parallel, `False` otherwise.
* `outformat`: Output file format. `tsv` (tab-separated values) or `tmx` (translation memory exchange format)

For example, `climbing.config`:

```
input: climbing.txt
output: climbing.out
sents: 10000
collection: paracrawl-en-de
lang: en
side: src
lang2: de
side2: trg
isparallel: False
outformat: tsv

```
Running `python3.7 miracle.py climbing.config` will build a tab-separated corpus of 10000 en-de sentences from Paracrawl EN-DE, based on `climbing.txt` (monolingual text in English), storing it in `climbing.out`. 

Another example:
```
input: patents.en-es
output: patents.out
sents: 100000
collection: paracrawl-en-es
lang: en
side: src
lang2: es
side2: trg
outformat: tmx
isparallel: True
```

This will build a TMX file, containing 100000 EN-ES Paracrawl sentences, based on the `patents.en-es` corpus, that contains parallel en-es text.

One last example:

```
input: godspeed.txt
output: godspeed.out
sents: 10000
collection: paracrawl-en-es
lang: es
side: trg
lang2: en
side2: src
isparallel: False
outformat: tsv
```

This configuration will make `miracle.py` to build a tab-separated file of 10000 sentences from Paracrawl EN-ES, based on `godspeed.txt`, which contains Spanish monolingual text.

## Algorithm overview

### ngrammer

The first step is the extraction of all posible n-grams (orders 8 to 1, using nltk) from the input text.  If a candidate n-gram contains punctuation or all of its tokens are stopwords, it's rejected. n-grams are then sorted by frequency, and assigned a score. The score is the product of the order of the n-gram and the frequency of appeareance in the input text. Higher scores mean that the  n-gram is more relevant.

### Grouping
Once all n-grams are extracted and sorted by score, they are grouped in four groups, each group containing  a 25% of the scores (not the n-grams). First three groups (i.e. the top 75% of scores) will be in the "regular group". The bottom 25% is called the "emergency group", because we'll only use it in case the regular group has been fully queried (more on this below).

If the  input is parallel, separated groups are built for source and target.

After grouping, scores that contains more than 200 n-grams are splitted in batches of 200 n-grams, in order to avoid Solr querying limits.

### Querying solr

Given that we want to retrieve a total amount of sentences `sents`, we "distribute" that amount between all the  groups of the "regular group". It is: we divide `sents` by the amount of scoring groups. This value is the base "sentences per page" (spg) (in case of a group having different batches, each batch gets an equal portion of the spg)

Once obtained the base spg, a booster is applied: the top 25% of groups get a x4 booster (meaning that Solr will be queried for 4xspg sentences from this groups), 25%-50% get a x2,  and 50%-75% group gets no booster. Emergency group, if needed, does also get no booster at all.
Thus, in the best case, querying the top-25% with a x4 booster will result in the total amount of desired sentences.

In short: for each scoring group (or batch, if the group is too large), a single query to Solr is performed, with the different n-grams in the group "joined" with `OR` clauses, for a amount of spgxbooster sentences.

If the amount of retrieved results for a given group is below the spgxbooster, it means that there are no more results for this group (or batch), and we mark it as "done", and won't be queried in future rounds.

When all groups are queried after a first round, we make use of the pagination feature of Solr, querying for the next page of results, until all groups are marked as done, or the desired amount of sentences is obtained.

In order to avoid duplicates, the identificator of each Solr entry is kept in a set, discarding sentences that had already been added to the output.

In case that the regular group has been fully queried and the desired amount of output sentences has not been met, the same querying process is repeated but for the emergency group.

In case of a parallel input, half of the total amount of results is retrieved for the source, and the other half for the target.

## Similarity measure

In order to get a sense of how similar the output and input sentences are, a "similarity measure" is provided.

We first calculate the best case, in which all the retrieved sentences come from the top-25% group, with a x4 booster. We multiply the score of each group by 4xspg, and sum it for all groups (in the top-25%). This will be the theorical max. similarity.

Then, when querying Solr, for each retrieved sentence we accumulate the score of the group it came from. This value will be the accumulated similarity.

Then, we return similarity he accumulated similarity in relation to the max. similarity. For example, if the max similarity is 1000, and the accumulated similarity is 800,  similarity is 80%.

## Example

### Config file
```
input: tiny-test.txt
output: tiny-test.out
sents: 20
collection: paracrawl-en-es
lang: en
side: src
lang2: es
side2: trg
isparallel: False
outformat: tsv
```

### Input file
```
Twined knitting is an traditional Scandanavian knitting technique dating back at least to the 17th century in Sweden.
Some beautiful, subtle patterns can be made in twined knitting using purled stitches -either purling alternately with both strands, or knitting with one strand and purling the other.
To prepare the yarn for knitting first be sure it's a center pull ball, then find both ends.
and use it to knit the next stitch...
Pull the two strands out a good length before beginning to knit.
Then knit one stitch as you normally would...
```

### Command run
```
python3.7 miracle.py tiny-test.config 
```

### Output file
```
https://whatsbestinlife.com/knit/4/     https://es.whatsbestinlife.com/knit/4/  You can also download our knitting pattern below the text for free.     También puede descargar nuestro patrón de tejido debajo del texto de forma gratuita.
http://www.crochetconcupiscence.com/2013/03/10-niche-crochet-techniques-to-expand-your-skills/  http://www.crochetconcupiscence.com/es/2013/03/10-niche-crochet-techniques-to-expand-your-skills/       Many people say that this type of technique combines crochet and knitting.     Muchas personas dicen que este tipo de técnica combina ganchillo y tejido.
http://www.podiezd.com/en/materials-plaster-works.html  www.podiezd.com/en/materials-plaster-works.html As knitting substance it apply in the simple and mixed clay solutions.  En calidad de la sustancia que teje la aplican en las soluciones simples y mezcladas de barro.
https://en.babygraz.com/drugoe/ https://en.babygraz.com/drugoe/1/       Knitting is a very exciting and at the same time useful activity.       Tejer es una actividad muy emocionante y al mismo tiempo útil.
https://whatsbestinlife.com/mother39s-day/      https://whatsbestinlife.com/mother39s-day/1/    The four different knitting patterns make your baby blanket an absolute gem.    Los cuatro patrones de tejido diferentes hacen que la manta de tu bebé sea una joya absoluta.
www.sice.oas.org/dispute/wto/ds285/ds285a1e.asp sice.oas.org/dispute/wto/ds246/ds246r1e.asp     As a result production is less standardized, requiring different types of knitting machines and a greater number of workers employed.   Como consecuencia de ello, la producción está menos uniformizada y requiere distintos tipos de máquinas de tejer y un número mayor de trabajadores.
https://www.anabolic-steroid-powder.com/sale-5329898-peptide-protein-hormones-matrixyl-for-getting-rid-of-under-eye-bag.html    http://spanish.anabolic-steroid-powder.com/sale-5329898-peptide-protein-hormones-matrixyl-for-getting-rid-of-under-eye-bag.html Cells called fibroblasts are responsible for knitting together wounds of the skin.     Las células llamadas los fibroblastos son responsables de hacer punto juntas hieren de la piel.
http://www.crochetconcupiscence.com/2014/11/11-ways-to-take-your-crochet-to-the-next-level/     http://www.crochetconcupiscence.com/es/2014/11/11-ways-to-take-your-crochet-to-the-next-level/  The most obvious choice for someone to explore alongside crochet is knitting. La opción más obvia para alguien explorar junto con ganchillo es tejer.
http://www.hisky.de/en/tag/decathlon/   http://www.hisky.de/es/tag/chaos/       Sure it's a great concept children as closer to the sports equipment.   Claro que es un gran concepto que los niños más cerca de los equipos deportivos.
www.storyboardthat.com/lesson-plans/the-great-gatsby-by-f-scott-fitzgerald      www.storyboardthat.com/es/lesson-plans/el-gran-gatsby-de-f-scott-fitzgerald     Plants absorb light energy from the sun and use it to produce glucose.  Las plantas absorben la energía luminosa del sol y la usan para producir glucosa.
www.cancer.gov/publications/dictionaries/cancer-terms/def/rna   www.cancer.gov/espanol/publicaciones/diccionario/def/arn        RNA can be made in the laboratory and used in research studies. El ARN se puede producir en el laboratorio y se usa en estudios de investigación.
http://vidaydinero.com/personalfinance/experts/practicalmoneymatters/columns_2014/0606_JobTipsGrads.php?print=y http://vidaydinero.com/spanish/at_home/pmm/columns_2014/0606_JobTipsGrads.php   Before applying, research the company to make sure it's a good fit.     Antes de postularse, investiguen a la compañía para asegurarse de que sea conveniente.
http://luisprada.com/Protected/et_technologies_and_viable_counter_strategies.htm        http://luisprada.com/Protected/tecnologias_et_y_contra_estrategias_viables.htm  When a problem is faced decisions regarding effective action can be made.       Cuando se enfrenta un problema, se pueden tomar decisiones respecto de una acción efectiva.
http://www.playteengirlgames.com/teen-girl-games/5878/delicious-vegetable-lasagne.html  http://www.playteengirlgames.com/es/teen-girl-games/5878/delicious-vegetable-lasagne.html       Absolutely gorgeous and it's a perfect meal for a health conscious family.      Absolutamente magnífico y es una comida perfecta para una familia consciente de la salud.
www.messaggiamo.com/career/index-25.html        www.messaggiamo.com/es/career/index-25.html     It's a new day and age, while you may potentially find work.    Es un nuevo día y la edad, mientras que potencialmente puede encontrar trabajo.
http://familydoctor.org/familydoctor/en/healthcare-management/self-care/health-information-on-the-web-finding-reliable-information.printerview.html     http://familydoctor.org/familydoctor/en/healthcare-management/self-care/health-information-on-the-web-finding-reliable-information.html        It's a good idea to double-check information you read on commercial websites.   Es una buena idea verificar la información que usted lee en sitios Web comerciales.
www.katia.com/blog/en/how-to-knit-a-kimono/     www.katia.com/sewing-patterns.html/patterns.html?nivel[]=2      The cold winter weather is coming, an ideal time for knitting socks.    No Comments Llega el frío invierno, momento ideal para tejer calcetines.
https://www.cristalljoia.com/epages/eb1906.sf/en_GB/?ViewObjectPath=%2FShops%2Feb1906%2FCategories%2F%22Piedras%20Curativas%22%2FCHAKRAS        https://www.cristalljoia.com/epages/eb1906.sf/en_GB/?ViewAction=View&ObjectID=4056543&PageSize=10&Page=2        The term chakra comes from Sanskrit and means spiral or circular knitting.     El termino chakra viene del sánscrito y significa espiral o punto circular.
https://whatsbestinlife.com/knit/4/     https://es.whatsbestinlife.com/knit/4/  With our free knitting pattern you can knit it yourself at home.        Con nuestro patrón de tejido libre puede tejerlo usted mismo en casa.
https://whatsbestinlife.com/summer/2/   https://whatsbestinlife.com/diy/2/      Knitting needles can quickly be misplaced somewhere or disappear between other things.  Las agujas de tejer pueden perderse rápidamente en algún lugar o desaparecer entre otras cosas.
```



## About the name

Have your sentences multiplied: `miracle.py` is like the loaves and fish miracle -but with text!

> Jesus asked them, “How many loaves have you?” They said, “Seven, and a few small fish.” Then ordering the crowd to sit down on the ground, he took the seven loaves and the fish; and after giving thanks he broke them and gave them to the disciples, and the disciples gave them to the crowds. And all of them ate and were filled; and they took up the broken pieces left over, seven baskets full. 
>
> Matthew 15:32-39