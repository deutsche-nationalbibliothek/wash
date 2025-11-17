# Web Archive Shapes and Schema

Web archiving is the endeavor of preserving the web.
The web is born-digital, multimedial, consist of hyper text, and distributed resources.
As such it is fundamentally different to other media types, that are traditionally collected in archives and libraries.
To govern the archival process, a data model is required that provides the flexibility to express and describe the web archival materials properties.
The [Resource Description Framework (RDF)](https://www.w3.org/TR/rdf11-primer/) provides such a data model build on top and into the web technology stack.

## Background

The object of observation is the *live web*, specifically [Web pages](https://www.w3.org/1999/05/WCA-terms/#page) and [Web sites](https://www.w3.org/1999/05/WCA-terms/#site) (See also [Web Characterization Terminology & Definitions Sheet](https://www.w3.org/1999/05/WCA-terms/)).
A web crawl or [Harvest](https://netpreserve.org/web-archiving/about-archiving/) is performed with a web crawler that is configures with seed URLs to indicate web pages that are collected.
The crawler produces [WARC](https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/) files as output.
The libraries catalog serves as an index of the holdings and as a research tool to discover the contents of the collection.
As a means for structuring the overall collection sets of archive contents are grouped in individually named thematic collections.

## Aim

The aim of the repository is to comprise tools to model web archive material in RDF.
To create the data schema we make use of existing RDF vocabularies to increase the reuse of previous work and interlinking with the Web of Data.

## Abstract Model

The abstract model is built around various concepts of the live web and web archives.
Main concepts are: **Crawl**, **Seed**, **WARC file**, **WARC record**, **Snapshot** (related terms: memento, time slice), and **Collection**.

## Profiles

> [!WARNING]
> The terms used from the DOWARC vocabulary are not yet stable. Special caution is required. You need to prepare for future work to update the terms, once things get stable.

The abstract model is realized in profiles.
For the description of collections we have so far elaborated the following profiles, to cover different usage scenarios.

**DC**, just using [Simple Dublin Core](https://www.dublincore.org/resources/glossary/simple_dublin_core/) (simple DC) properties, which is helpful e.g. to implement an [OAI-PMH](https://www.openarchives.org/OAI/openarchivesprotocol.html) [`oai_dc`](https://www.openarchives.org/OAI/2.0/oai_dc.xsd) interface.

**DC+**, some simple DC properties put values into on pot, that should be distinguished and thus suffers from information loss. Those properties are expressed redundantly alongside the simple DC properties. This allows to derive the *Linked Data* profiles expression from the data.

**Linked Data**, includes the most expressive properties along with the context of the web of data. *(This will maybe come in the future.)*

**Full**, includes all properties, DC and other Linked Data vocabularies, information is stored redundantly.