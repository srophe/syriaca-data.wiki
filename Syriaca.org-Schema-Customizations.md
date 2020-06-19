# Table of Contents
[Overview](#overview)

[ODD Chaining](#ODD-Chaining)

[The Srophé ODD](#the-srophé-ODD)

[The Syriaca All ODD](#the-syriaca-All-ODD)

[The Syriaca Places ODD](#the-syriaca-Places-ODD)

[Schematron](#schematron)

# Overview
[Syriaca.org](http://syriaca.org) is a Linked Open Data (LOD) oriented project using the Text Encoding Initiative (TEI) standard of XML to encode data about core entities (persons, places, works, manuscripts, and bibliography) relevant to the field of Syriac Studies. Syriaca.org uses the TEI because it offers a widely-used standard for humanities projects and because it allows us to capture the nuances of the textual source base we draw upon when encoding data. The LOD-oriented nature of the project, especially the fact that Syriaca.org does not focus on the encoding of texts but rather focuses on the encoding of LOD derived from texts, means that Syriaca.org's use of the TEI is somewhat idiosyncratic. 

Syriaca.org's research goals have also required the development of the [Srophé Application](https://srophe.app/), an open source eXist-DB application for TEI projects dealing with Cultural Heritage Information. As more and more projects begin to use the Srophé App, users have expressed interest in having a customized TEI schema that will facilitate the encoding of data in ways that the Srophé App expects.

The various needs of Syriaca.org and users of the Srophé App have required the creation of a series of customized schemas that can be applied to different data types and different projects. This project is very much a work in progress. This wiki documents the current state of this customization work.

[For more on TEI schema customization, see the chapters on ["Documentation Elements"](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/TD.html) and ["Using the TEI"](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/USE.html) in the TEI Guidelines.]

# ODD Chaining
Out of the various processes available for producing TEI customizations, Syriaca.org writes ODD files (a distinctive type of TEI XML file) that can be used to produce a RelaxNG schema against which a TEI file can be validated. Given the need to have schema customizations that apply to different data types and can offer some assistance to projects outside Syriaca.org, we have taken the approach of producing a series of chained ODD files. When generating a schema out of an independent (i.e. un-chained) ODD, the source for that file is the TEI (generally TEI P5 All but any TEI subset, i.e. TEILite, could be the source). ODD chaining entails having an initial ODD with the TEI as its source followed by subsequent ODD files that use an earlier ODD customization as their source. 

Syriaca.org has produced an initial ODD customization for all Srophé projects. This customization takes a subset of TEI P5 All elements and attributes, constrains how these can be used in different contexts, and introduces a customized attribute in the Srophé namespace. That customization then becomes the source for a Syriaca All ODD that constrains the Srophé ODD for features common to most Syriaca.org data types: persons, places, manuscripts, works, bibliography. The final link in the chain is separate customized ODD files for each of these data types. Each of these ODD files uses the Syriaca All ODD as its source. 

As of June 2020, only the Syriaca Places ODD is in use and the other data types are validating against the Syriaca All ODD.

[For more on ODD chaining see Lou Bernard's [ODD Chaining for Beginners](https://teic.github.io/TCW/howtoChain.html).]

# The Srophé ODD


# The Syriaca All ODD


# The Syriaca Places ODD

# Schematron
As discussed in the [Srophé ODD](#the-srophé-ODD) section, we have created the @srophe:tags attribute. Schematron can handle paths and rules that include a prefix designation (in this case "srophe:") but an ODD files with embedded schematron rules cannot properly render those rules in the RelaxNG schema. As a result, Syriaca.org uses a [stand-alone schematron file](https://github.com/srophe/srophe-eXist-app/blob/master/documentation/schemas/uniqueLangHW.sch) for validation rules that contain the @srophe:tags attribute. 

Syriaca.org indicates that certain name variants are "headwords." We do not consider these to be canonical forms of the name. Rather they are variants that appear in headings for each entity. The schematron rules in this stand-alone file ensure that there is one and only one headword in English (@xml:lang="en") and that no language contains more than one headword.

For more on Syriaca.org headwords in the context of place data, see the [Encoding Manual for the Syriac Gazetteer](https://github.com/srophe/srophe-app-data/wiki/TEI-Encoding-Manual-for-The-Syriac-Gazetteer#srophetagssyriaca-headword). 