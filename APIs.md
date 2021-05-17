# Introducción
Una API (Application Programming Interfaces) es un conjunto de protocolos, subrutinas y herramientas que posibilitan el intercambio de datos. Facilita la comunicación con un producto o servicio, en nuestro caso bases de datos de carácter o interés bibliométrico. Gracias a ello el proceso de recuperación se vuelve más flexible y agiliza, pues se puede solicitar los metadatos que realmente necesitamos y automatizar el proceso.

Existen diferentes tipos de arquitecturas, siendo una de las más populares la API REST(representationalstatetransfer). Esta se basa en el protcolo HTTP. De igual manera, algunas de ellas ofrecen una pequeña interfaz con la que realizar dicha petición de manera muy sencilla, comúnmente conocida como _simple query_.

# APIs bibliométricas

| API | Acceso |
| ------------- | ------------- |
| arXiv  | [API](https://arxiv.org/help/api/basics)  |
| Altmetric.com  | [API](http://api.altmetric.com/)  |
| Cobaltmetrics  | [API](https://cobaltmetrics.com/docs/api)  |
| Crossref  | [API](https://github.com/CrossRef/rest-api-doc), [Simple Query](https://apps.crossref.org/SimpleTextQuery)  |
| Crossref Event Data  | [API](https://www.eventdata.crossref.org/guide/service/quickstart/)  |
| DOAJ  | [API](https://doaj.org/api/v2/docs)  |
| Lens  | [API](https://www.lens.org/lens/user/subscriptions#scholar)  |
| ORCID  | [API](https://info.orcid.org/documentation/api-tutorials/api-tutorial-searching-the-orcid-registry/)  |
| PlumX  | [API](https://dev.elsevier.com/documentation/PlumXMetricsAPI.wadl)  |
| Scopus  | [API](https://dev.elsevier.com/)  |
| Unpaywall  | [API](https://unpaywall.org/products/api), [Simple Query](https://unpaywall.org/products/simple-query-tool)   |


# APIs complementarias
* Gender API

# Software
Existen algunas herramientas que ofrecen opciones para acceder a datos de estas APIs:
* [VOSviewer](https://www.vosviewer.com/)

# Paquetes
## R
* Altmetric.com - [rAltmetric](https://cran.r-project.org/web/packages/rAltmetric/)
* arXiv - [aRxiv](https://cran.r-project.org/web/packages/aRxiv/)
* Crossref - [rcrossref](https://cran.r-project.org/web/packages/rcrossref/)
* DOAJ - [jaod](https://cran.r-project.org/web/packages/jaod/)
* Scopus -  [rscopus](https://cran.r-project.org/web/packages/rscopus/)
* Unpaywall - [roadoi](https://cran.r-project.org/web/packages/roadoi/)
* Web of Science - [wosr](https://cran.r-project.org/web/packages/wosr/)

# Más información
- [¿Qué es una API? Qué son las API y para qué sirven](https://www.redhat.com/es/topics/api/what-are-application-programming-interfaces)
