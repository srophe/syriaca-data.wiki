# Overview
_The Syriac Gazetteer_ is a geographical reference work of [Syriaca.org](http://www.syriaca.org/) for places relevant to Syriac studies. For each place there is a brief description; other, optional, features include Events and Attestations. Each place record is encapsulated in a `<place>` element within a `<listPlace>` element within the `<body>` of a TEI document.  The majority of the content of the `<teiHeader>` will be standard across all places, but some elements will be specific to this place or this TEI file.  The structure of every TEI file for Syriaca.org places should look as follows, with the parts relevant to individual places indicated by ....

``` <?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng" schematypens="http://relaxng.org/ns/structure/1.0"?>
<TEI
	xml:lang="en"
	xmlns:xi="http://www.w3.org/2001/XInclude"
	xmlns:svg="http://www.w3.org/2000/svg"
	xmlns:math="http://www.w3.org/1998/Math/MathML"
	xmlns="http://www.tei-c.org/ns/1.0">
   <teiHeader>
    	<fileDesc>
        	<titleStmt>
			<title level="a" xml:lang="en">...</title>
			<title level="m" xml:lang="en">The Syriac Gazetteer</title>
            		<sponsor>Syriaca.org: The Syriac Reference Portal</sponsor>
            		<funder>...</funder>
            		<principal>David A. Michelson</principal>
            		<editor role="general" ref="...">...</editor>
			<editor role="creator" ref="...">...</editor>
			...
          		<respStmt>
				<resp>... by</resp>
				<name>...</name>
      			</respStmt>
			...
        	</titleStmt>
        	<editionStmt>
            		<edition n="1.0"/>
        	</editionStmt>
        	<publicationStmt>
            		<authority>Syriaca.org: The Syriac Reference Portal
			</authority>
            		<idno type="URI">http://syriaca.org/place/.../tei</idno>
      			<availability>
                		<licence
                                 target="http://creativecommons.org/licenses/by/3.0/">
                    		<p>Distributed under a Creative Commons Attribution 3.0 Unported License</p>
                                 ...
 	               	        </licence>
            		</availability>
            		<date>...</date>
                </publicationStmt>
        	<sourceDesc>
            		<p>Born digital.</p>
        	</sourceDesc>
    	</fileDesc>
	<encodingDesc>
		<editorialDecl>
			<p>Normalized capitalization of GEDSH names.</p>
			...
	        </editorialDecl>
		<classDecl>
			<taxonomy>
				<category xml:id="syriaca-headword">
					<catDesc>The name used by Syriaca.org for document titles, citation, and disambiguation. While headwords are usually created from primary source citations, those without source attributes may not be attested in extant sources. They are included only to aid the reader for the purpose of disambiguation. These names have been created according to the Syriac.org guidelines for headwords: <ref target="http://syriaca.org/documentation/headwords">
http://syriaca.org/documentation/headwords</ref>.</catDesc>
				</category>
				...
			</taxonomy>
		</classDecl>
</encodingDesc>
	<profileDesc>
         <langUsage>
		<language ident="syr">
			Unvocalized Syriac of any variety or period</language>
           	<language ident="syr-Syrj">Vocalized West Syriac</language>
           	<language ident="syr-Syrn">Vocalized East Syriac</language>
           	<language ident="en">English</language>
           	<language ident="ar">Arabic</language>
         </langUsage>
	</profileDesc>
    	<revisionDesc>
		...
        	<change who="..." n="1.0" when="..."> CREATED: place </change>
    	</revisionDesc>
   </teiHeader>
   <text>
    	<body>
        	<listPlace>
            		<place>
				...
			</place>
			...
        	</listPlace>
    	</body>
   </text>
</TEI>
```

In addition to the core elements described above, a place record may optionally contain additional information indicating events which happened in or to that place, religious affiliations, attestations of a name in a primary source, indications that a name is erroneous, or relationships to other places.  Confessional affiliations and events will be indicated by elements within a `<place>` element, respectively by `<state>` and `<event>` elements.  Attestations will be encapsulated within an `<event>` which is linked to the `<placeName>` by a `<link>` element, while erroneous names will be indicated by a `<note>` which is linked to the name.  Relationships can be encoded using a sibling of the `<place>` element within the `<listPlace>` element, namely `<relation>`.

# The TEI Header
The `<teiHeader>` is a mandatory element of every TEI file, and it encodes important information about the process which created this file.  Every `<teiHeader>` element contains a `<fileDesc>` element (information about the creation of a file), an `<encodingDesc>` element (editorial rules), a `<profileDesc>` element (non-bibliographic aspects of a text), and a `<revisionDesc>`  element (history of revisions).  

## <fileDesc>
Each `<fileDesc>` element contains (in order) a `<titleStmt>`, an `<editionStmt>`, a `<publicationStmt>`, and a `<sourceDesc>`.
