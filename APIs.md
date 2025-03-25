# Introducción
Una API (Application Programming Interfaces) es un conjunto de protocolos, subrutinas y herramientas que posibilitan el intercambio de datos. Facilita la comunicación con un producto o servicio, en nuestro caso bases de datos de carácter o interés bibliométrico. Gracias a ello el proceso de recuperación se vuelve más flexible y agiliza, pues se puede solicitar los metadatos que realmente necesitamos y automatizar el proceso. En este sentido, identificadores como el DOI o ORCID se vuelven clave para realizar esa conexión entre fuetes.

<p align="center">
<img src="https://raw.githubusercontent.com/Wences91/Fuentes_de_informacion/main/Im%C3%A1genes/Conexiones_identificadores.png" alt="drawing" width="75%"/>
</p>

Existen diferentes tipos de arquitecturas, siendo una de las más populares la API REST(representationalstatetransfer). Esta se basa en el protcolo HTTP. De igual manera, algunas de ellas ofrecen una pequeña interfaz con la que realizar dicha petición de manera muy sencilla, comúnmente conocida como _simple query_ e, incluso, a veces ofrecen una API Sandbox, un pequeño entorno de prueba para comprobar el funcionamiento de la API. Debido a las diferencias entre API y los problemas para tratar con documentación diversas, existe un framework común para documentar las APIs REST que se denomina swagger.

# APIs bibliométricas

| API | Tipo | Acceso | Documentación |
| ------------- | ------------- | ------------- | ------------- |
| Altmetric Details Page API  | Agregador altmétrico | Público | [DOC](http://api.altmetric.com/)  |
| Altmetric Explorer API | Agregador altmétrico | Privado | [DOC](https://help.altmetric.com/support/solutions/articles/6000241368-introduction-to-the-explorer-api) |
| AMiner  | Base de datos/agregador bibliográfico | Público | [DOC](http://doc.aminer.org/en/latest/index.html)
| arXiv  | Repositorio | Público | [DOC](https://arxiv.org/help/api/user-manual)  |
| BASE | Base de datos/agregador bibliográfico | Público | [DOC](https://www.base-search.net/about/download/base_interface.pdf)  |
| biorXiv  | Repositorio | Público | [DOC](https://api.biorxiv.org/)  |
| CIRC | Índice | Privado | [DOC](https://clasificacioncirc.es/servicios) |
| COCI | Índice | Público  | [DOC](https://opencitations.net/index/coci/api/v1) |
| CORE | Base de datos/agregador bibliográfico | Público | [DOC](https://core.ac.uk/documentation/api), [Swagger](https://core.ac.uk/searchAssets/docs/) |
| Crossref | Base de datos/agregador bibliográfico | Público  | [DOC](https://www.crossref.org/documentation/retrieve-metadata/rest-api/), [Swagger](https://api.crossref.org/swagger-ui/index.html), [Simple Query](https://apps.crossref.org/SimpleTextQuery)  |
| Crossref Event Data | Agregador altmétrico | Público | [DOC](https://www.eventdata.crossref.org/guide/service/event-data-service/)  |
| DataCite | Base de datos/agregador bibliográfico | Público  | [DOC](https://support.datacite.org/docs/api) |
| Dialnet CRIS | Base de datos/agregador bibliográfico | Privado | [Swagger](https://dialnet.unirioja.es/ws/dialnetcris-sandbox/v2/swagger-ui.html) |
| Dimensions Metrics | Índice | Público | [DOC](https://dimensions.figshare.com/articles/journal_contribution/Dimensions_Metrics_API_Documentation/5783694)  |
| Dimensions Search Language | Base de datos/agregador bibliográfico | Privado | [DOC](https://docs.dimensions.ai/dsl/)  |
| DOAJ | Índice | Público | [DOC](https://doaj.org/api/v2/docs)  |
| DOAB | Índice | Público | [DOC](https://doabooks.org/en/article/api-search-doab)  |
| Dissemin | Base de datos/agregador bibliográfico | Público | [DOC](https://dissemin.readthedocs.io/en/latest/api.html)  |
| Europe PMC | Base de datos/agregador bibliográfico | Público | [DOC](https://europepmc.org/developers) |
| Fatcat | Base de datos/agregador bibliográfico | Público | [DOC](https://guide.fatcat.wiki/http_api.html) |
| Figshare | Repositorio | Público | [DOC](https://docs.figshare.com/)  |
| IEEE Metadata Search API | Editorial | Privado | [DOC](https://developer.ieee.org/docs) |
| IEEE Open Access API | Editorial | Privado | [DOC](https://developer.ieee.org/docs) |
| InCites  | Base de datos/agregador bibliográfico | Privado | [DOC](https://developer.clarivate.com/apis/incites), [Swagger](https://api.clarivate.com/swagger-ui/?url=https%3A%2F%2Fdeveloper.clarivate.com%2Fapis%2Fincites%2Fswagger)  |
| Lens Scholarly API | Base de datos/agregador bibliográfico | Público | [DOC](https://docs.api.lens.org/)  |
| OCC | Índice | Público  | [DOC](https://opencitations.net/api/v1) |
| Open Access Button | Base de datos/agregador bibliográfico | Público | [DOC](https://openaccessbutton.org/api) |
| OpenAIRE | Base de datos/agregador bibliográfico | Público | [DOC](https://graph.openaire.eu/develop/) |
| OpenAlex | Base de datos/agregador bibliográfico | Público | [DOC](https://docs.openalex.org/api) |
| ORCID Member API | Índice | Privado | [DOC](https://info.orcid.org/documentation/features/member-api/), [Sandbox](https://api.sandbox.orcid.org/v2.0/)  |
| ORCID Public API | Índice | Público | [DOC](https://info.orcid.org/documentation/features/public-api/) |
| Paperbuzz | Base de datos/agregador bibliográfico | Público | [DOC](https://paperbuzz.org/api) |
| PLOS API | Editorial | Público | [DOC](https://api.plos.org/) |
| PlumX Metrics | Agregador altmétrico | Privado | [DOC](https://dev.elsevier.com/documentation/PlumXMetricsAPI.wadl)  |
| PubMed | Base de datos/agregador bibliográfico | Público | [DOC](https://www.ncbi.nlm.nih.gov/pmc/tools/developers/) |
| ROR | Índice | Público | [DOC](https://ror.readme.io/docs/rest-api) |
| SciELO | Base de datos/agregador bibliográfico | Público | [DOC](https://scielo.readthedocs.io/)  |
| ScienceDirect | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/sciencedirect.html)  |
| scite | Base de datos/agregador bibliográfico | Privado | [DOC](https://scite.ai/apiterms)  |
| SciVal  | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/scival.html)  |
| Scopus  | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/scopus.html)  |
| Semantic Scholar | Base de datos/agregador bibliográfico | Público | [DOC](https://api.semanticscholar.org/)  |
| Sherpa Romeo | Índice | Público | [DOC](https://v2.sherpa.ac.uk/api/), [Swagger](https://app.swaggerhub.com/apis/gobfrey/v2.sherpa-api/) |
| Springer Nature API | Editorial | Privado | [DOC](https://dev.springernature.com/) |
| Ulrichsweb | Índice | Privado | [DOC](https://knowledge.exlibrisgroup.com/Ulrich's/Product_Documentation/Configuring/Ulrichsweb_API) |
| Unpaywall  | Base de datos/agregador bibliográfico | Público | [DOC](https://unpaywall.org/products/api), [Simple Query](https://unpaywall.org/products/simple-query-tool)   |
| Web of Science API Expanded | Base de datos/agregador bibliográfico | Privado | [DOC](https://developer.clarivate.com/apis/wos), [Swagger](https://developer.clarivate.com/apis/wos/swagger)   |
| Web of Science API Lite | Base de datos/agregador bibliográfico | Privado | [DOC](https://developer.clarivate.com/apis/woslite), [Swagger](https://developer.clarivate.com/apis/woslite/swagger)   |
| Web of Science Journals API | Índice | Privado | [DOC](https://developer.clarivate.com/apis/wos-journal), [Swagger](https://developer.clarivate.com/apis/wos-journal/swagger)  |
| Wikidata (OpenCitations) | Base de datos/agregador bibliográfico | Público | [DOC](https://opencitations.net/index/wikidata/api/v1) |
| WorldCat Identities | Índice | Privado | [DOC](https://www.oclc.org/developer/api/oclc-apis/worldcat-identities/identity-resource.en.html)   |
| WorldCat Search API | Base de datos/agregador bibliográfico | Privado | [DOC](https://developer.api.oclc.org/wcv2)   |
| Zenodo | Repositorio | Público | [DOC](https://developers.zenodo.org/#rest-api)   |

# APIs complementarias
* BibSonomy - [DOC](https://bitbucket.org/bibsonomy/bibsonomy/wiki/documentation/api/REST%20API)
* Bluesky - [DOC](https://docs.bsky.app/)
* ChatGPT - [DOC](https://platform.openai.com/docs/introduction)
* Gender API - [DOC](https://gender-api.com/en/api-docs/v2)
* Genderize.io - [DOC](https://genderize.io/)
* GitHub - [DOC](https://docs.github.com/en/rest)
* Internet Archive - [DOC](https://archive.org/services/docs/api/)
* MediaWiki - [DOC](https://www.mediawiki.org/w/api.php)
* Mendeley - [DOC](https://api.mendeley.com/apidocs/docs)
* NLP API - [DOC](https://english.api.rakuten.net/Recognant/api/natural-language-processing-understanding-personality-analysis-tone-intent/endpoints)
* protocols.io - [DOC](https://apidoc.protocols.io/)
* Publons - [DOC](https://publons.com/api/v2/)
* Stack Exchange -[DOC](https://api.stackexchange.com/docs)
* X (Twitter) - [DOC](https://developer.twitter.com/en/docs/twitter-api)
* Wikidata - [DOC](https://www.wikidata.org/wiki/Wikidata:REST_API)
* Wikipedia - [DOC](https://en.wikipedia.org/w/api.php)
* Zotero - [DOC](https://www.zotero.org/support/dev/web_api/v3/start)
* APIs gratuitas - [public-apis](https://github.com/public-apis/public-apis)

# Paquetes
En su mayoría, estos paquetes son realizados por personas ajenas a dichos servicios, por lo que no cuentan con un fuerte soporte y mantenimiento.

| API | R | Python |
| ------------- | ------------- | ------------- |
| Altmetric.com  | [rAltmetric](https://cran.r-project.org/web/packages/rAltmetric/)  | [pyaltmetric](https://pypi.org/project/pyaltmetric/)  |
| arXiv  | [aRxiv](https://cran.r-project.org/web/packages/aRxiv/)  | [arxiv](https://pypi.org/project/arxiv/)  |
| CORE  | [rcoreoa](https://cran.r-project.org/web/packages/rcoreoa/)  |   |
| Crossref  | [rcrossref](https://cran.r-project.org/web/packages/rcrossref/)  | [crossrefapi](https://pypi.org/project/crossrefapi/)  |
| Dimensions  | [dimensionsR](https://cran.r-project.org/web/packages/dimensionsR/)  | [dimcli](https://pypi.org/project/dimcli/)  |
| DOAJ  | [jaod](https://cran.r-project.org/web/packages/jaod/)  |   |
| Figshare  | [rfigshare](https://cran.r-project.org/web/packages/rfigshare/)  |   |
| Google Scholar (_vía scraping_)  | [scholar](https://cran.r-project.org/web/packages/scholar/)  | [scholarly](https://pypi.org/project/scholarly/)  |
| OpenAlex | [openalexR](https://cran.r-project.org/web/packages/openalexR/) | [PyAlex](https://pypi.org/project/pyalex/) |
| ORCID  | [rorcid](https://cran.r-project.org/web/packages/rorcid/)  | [orcid](https://pypi.org/project/orcid/)  |
| PubMed | [pubmedR](https://cran.r-project.org/web/packages/pubmedR/) | [PyMed](https://pypi.org/project/pymed/) |
| Sherpa Romeo | [rromeo](https://cloud.r-project.org/web/packages/rromeo/index.html) | |
| Scopus  | [rscopus](https://cran.r-project.org/web/packages/rscopus/)  | [pybliometrics](https://pypi.org/project/pybliometrics/), [pyscopus](https://pypi.org/project/pyscopus/)  |
| Unpaywall  | [roadoi](https://cran.r-project.org/web/packages/roadoi/)  | [unpywall](https://pypi.org/project/unpywall/)  |
| Web of Science  | [wosr](https://cran.r-project.org/web/packages/wosr/)  | [wos](https://pypi.org/project/wos/)  |
| Wikidata | [WikidataR](https://cran.r-project.org/web/packages/WikidataR/) | |


# Software
Existen algunas herramientas que ofrecen opciones para acceder a datos de estas APIs:
* [Bibliometrix](https://www.bibliometrix.org/)
* [CompleMetrix](https://complemetrix.net/)
* [CiteSpace](http://cluster.cis.drexel.edu/~cchen/citespace/)
* [Publish or Perish](https://harzing.com/resources/publish-or-perish)
* [VOSviewer](https://www.vosviewer.com/)

# Más información
- [¿Qué es una API? Qué son las API y para qué sirven](https://www.redhat.com/es/topics/api/what-are-application-programming-interfaces)
- [rOpenSci - open tools for open science](https://ropensci.org/)
