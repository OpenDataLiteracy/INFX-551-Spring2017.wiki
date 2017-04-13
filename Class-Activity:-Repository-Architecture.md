Most of us will never design a new curation system from the ground up. 
We will, by and large, develop upon existing software platforms. 

There are many existing open-source data repository platforms. Deciding between platforms can often be a daunting task - with no clear winner or loser.

So, this activity is aimed at evaluating a repository platform. 

In this course we're going to chose between two repository platforms. 

1. **[CKAN](https://ckan.org/)** - by the Open Knowledge Foundation [Demo](http://demo.ckan.org/)
2. **[Dataverse](http://dataverse.org/)** - by Harvard University [Demo](https://demo.dataverse.org/)

**Evaluation criteria**

In order to evaluate a repository, we need clear criteria about what makes one more suitable to our users' needs than any other. We do this in two ways:

1. Profiling the software itself
2. Creating user stories (more on that in a bit)

In choosing a repository platform we try to find the right balance between software (and our own skills) and user needs (or how well the software meets those needs). 

Here is an example of a profile I created for the [Qualitative Data Repository](https://docs.google.com/document/d/1_wB4SUWwsZYcYq87k4_GfFxL9pPYXDqFsTGwhXhriQY/edit)  

**Profile**

Here is a template you can use: 

*Platform-Name*

##Fedora:

- Language of codebase: 
- Current Release: 
- Current release under use: 
- API availability: 
- Type of Data accepted: 

**Major Strengths:** 

**Major weaknesses:** 

**Potential path to implementation:** 

---

Here is an example I wrote for the [FEDORA repository](http://fedorarepository.org/) when evaluating repository platforms for the Qualitative Data Repository. 

*Fedora*

- Language of codebase: Java
- Current Release: Fedora 4.0.2
- Current release under use: 3.4.2 (issued Feb 2011)
- API availability: RESTful APIs
- Type of Data accepted: ...

**Major Strengths:** Linked data, ontology integration, robust object ingest capabilities, provenance tracking, integrates with Drupal, already in use (sunk cost), highly customizable. 

**Major weaknesses:** Requires much customization, will require QDR upgrade in near future, development community is overly employed. 

**Potential path to implementation:** Continue in development process -recruit java developer that can upgrade us to 4.0, better design ingest and management of digital objects, simplify the publishing process. 
