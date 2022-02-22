# Introducción
Una API (Application Programming Interfaces) es un conjunto de protocolos, subrutinas y herramientas que posibilitan el intercambio de datos. Facilita la comunicación con un producto o servicio, en nuestro caso bases de datos de carácter o interés bibliométrico. Gracias a ello el proceso de recuperación se vuelve más flexible y agiliza, pues se puede solicitar los metadatos que realmente necesitamos y automatizar el proceso.

Existen diferentes tipos de arquitecturas, siendo una de las más populares la API REST(representationalstatetransfer). Esta se basa en el protcolo HTTP. De igual manera, algunas de ellas ofrecen una pequeña interfaz con la que realizar dicha petición de manera muy sencilla, comúnmente conocida como _simple query_ e, incluso, a veces ofrecen una API Sandbox, un pequeño entorno de prueba para comprobar el funcionamiento de la API. Debido a las diferencias entre API y los problemas para tratar con documentación diversas, existe un framework común para documentar las APIs REST que se denomina swagger.

# APIs bibliométricas

| API | Tipo | Acceso | Documentación |
| ------------- | ------------- | ------------- | ------------- |
| Altmetric Details Page API  | Agregador altmétrico | Público | [DOC](http://api.altmetric.com/)  |
| Altmetric Explorer API | Agregador altmétrico | Privado | [DOC](https://help.altmetric.com/support/solutions/articles/6000241368-introduction-to-the-explorer-api) |
| AMiner  | Base de datos/agregador bibliográfico | Público | [DOC](http://doc.aminer.org/en/latest/index.html)
| arXiv  | Repositorio | Público | [DOC](https://arxiv.org/help/api/user-manual)  |
| BASE | Base de datos/agregador bibliográfico | Público | [DOC](https://www.base-search.net/about/download/base_interface.pdf)  |
| BibSonomy | Gestión bibliográfica | Público  | [DOC](https://bitbucket.org/bibsonomy/bibsonomy/wiki/documentation/api/REST%20API) |
| COCI | Índice de citas | Público  | [DOC](http://opencitations.net/index/coci/api/v1) |
| CORE | Base de datos/agregador bibliográfico | Público | [DOC](https://core.ac.uk/documentation/api), [Swagger](https://core.ac.uk/searchAssets/docs/) |
| Crossref | Base de datos/agregador bibliográfico | Público  | [DOC](https://www.crossref.org/documentation/retrieve-metadata/rest-api/), [Swagger](https://api.crossref.org/swagger-ui/index.html), [Simple Query](https://apps.crossref.org/SimpleTextQuery)  |
| Crossref Event Data | Agregador altmétrico | Público | [DOC](https://www.eventdata.crossref.org/guide/service/event-data-service/)  |
| DataCite | Base de datos/agregador bibliográfico | Público  | [DOC](https://support.datacite.org/docs/api) |
| Dimensions Metrics | Índice de citas | Público | [DOC](https://dimensions.figshare.com/articles/journal_contribution/Dimensions_Metrics_API_Documentation/5783694)  |
| Dimensions Search Language (DSL) | Base de datos/agregador bibliográfico | Privado | [DOC](https://docs.dimensions.ai/dsl/)  |
| DOAJ | Base de datos/agregador bibliográfico | Público | [DOC](https://doaj.org/api/v2/docs)  |
| Dissemin | Base de datos/agregador bibliográfico | Público | [DOC](https://dissemin.readthedocs.io/en/latest/api.html)  |
| Europe PMC | Base de datos/agregador bibliográfico | Público | [DOC](https://europepmc.org/developers) |
| Fatcat | Base de datos/agregador bibliográfico | Público | [DOC](https://guide.fatcat.wiki/http_api.html) |
| Figshare | Base de datos/agregador bibliográfico | Público | [DOC](https://docs.figshare.com/)  |
| InCites  | [DOC](https://developer.clarivate.com/apis/incites), [Swagger](https://api.clarivate.com/swagger-ui/?url=https%3A%2F%2Fdeveloper.clarivate.com%2Fapis%2Fincites%2Fswagger)  |
| Lens  | [DOC](https://docs.api.lens.org/)  |
| Open Access Button | Base de datos/agregador bibliográfico | Público | [DOC](https://openaccessbutton.org/api) |
| OpenAIRE | Base de datos/agregador bibliográfico | Público | [DOC](https://graph.openaire.eu/develop/) |
| OpenAlex | Base de datos/agregador bibliográfico | Público | [DOC](https://docs.openalex.org/api) |
| ORCID Member API | Fuente complementaria | Privado | [DOC](https://info.orcid.org/documentation/features/member-api/), [Sandbox](https://api.sandbox.orcid.org/v2.0/)  |
| ORCID Public API | Fuente complementaria | Público | [DOC](https://info.orcid.org/documentation/features/public-api/) |
| Paperbuzz | Base de datos/agregador bibliográfico | Público | [DOC](https://paperbuzz.org/api) |
| PlumX Metrics | Agregador altmétrico | Privado | [DOC](https://dev.elsevier.com/documentation/PlumXMetricsAPI.wadl)  |
| Publons | Fuente complementaria | Público | [DOC](https://publons.com/api/v2/) |
| PubMed | Base de datos/agregador bibliográfico | Público | [DOC](https://www.ncbi.nlm.nih.gov/pmc/tools/developers/) |
| ROR | Fuente complementaria | Público | [DOC](https://ror.readme.io/docs/rest-api) |
| ScienceDirect | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/sciencedirect.html)  |
| Scite  | [DOC](https://scite.ai/apiterms)  |
| SciVal  | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/scival.html)  |
| Scopus  | Base de datos/agregador bibliográfico | Privado | [DOC](https://dev.elsevier.com/api_docs.html), [Swagger](https://dev.elsevier.com/scopus.html)  |
| Semantic Scholar  | [DOC](https://api.semanticscholar.org/)  |
| Ulrichsweb | Fuente complementaria | Privado | [DOC](https://knowledge.exlibrisgroup.com/Ulrich's/Product_Documentation/Configuring/Ulrichsweb_API) |
| Unpaywall  | [DOC](https://unpaywall.org/products/api), [Simple Query](https://unpaywall.org/products/simple-query-tool)   |
| Web of Science API Expanded  | [DOC](https://developer.clarivate.com/apis/wos), [Swagger](https://api.clarivate.com/swagger-ui/?url=https%3A%2F%2Fdeveloper.clarivate.com%2Fapis%2Fwos%2Fswagger)   |
| Web of Science API Lite  | [DOC](https://developer.clarivate.com/apis/woslite), [Swagger](https://api.clarivate.com/swagger-ui/?url=https%3A%2F%2Fdeveloper.clarivate.com%2Fapis%2Fwoslite%2Fswagger)   |
| WorldCat Identities  | [DOC](https://platform.worldcat.org/api-explorer/apis/worldcatidentities)   |
| WorldCat Search API  | [DOC](https://platform.worldcat.org/api-explorer/apis/wcapi)   |
| Zenodo  | [DOC](https://developers.zenodo.org/#rest-api)   |

# APIs complementarias
* Internet Archive - [DOC](https://archive.org/services/docs/api/)
* Gender API - [DOC](https://gender-api.com/en/api-docs/v2)
* GitHub - [DOC](https://docs.github.com/en/rest)
* MediaWiki - [DOC](https://www.mediawiki.org/w/api.php)
* NLP API - [DOC](https://english.api.rakuten.net/Recognant/api/natural-language-processing-understanding-personality-analysis-tone-intent/endpoints)
* protocols.io - [DOC](https://apidoc.protocols.io/)
* Twitter - [DOC](https://developer.twitter.com/en/docs/twitter-api)
* Wikipedia - [DOC](https://en.wikipedia.org/w/api.php)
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
| ORCID  | [rorcid](https://cran.r-project.org/web/packages/rorcid/)  | [orcid](https://pypi.org/project/orcid/)  |
| Scopus  | [rscopus](https://cran.r-project.org/web/packages/rscopus/)  | [pybliometrics](https://pypi.org/project/pybliometrics/), [pyscopus](https://pypi.org/project/pyscopus/)  |
| Unpaywall  | [roadoi](https://cran.r-project.org/web/packages/roadoi/)  | [unpywall](https://pypi.org/project/unpywall/)  |
| Web of Science  | [wosr](https://cran.r-project.org/web/packages/wosr/)  | [wos](https://pypi.org/project/wos/)  |


# Software
Existen algunas herramientas que ofrecen opciones para acceder a datos de estas APIs:
* [VOSviewer](https://www.vosviewer.com/)

# Más información
- [¿Qué es una API? Qué son las API y para qué sirven](https://www.redhat.com/es/topics/api/what-are-application-programming-interfaces)
- [rOpenSci - open tools for open science](https://ropensci.org/)
