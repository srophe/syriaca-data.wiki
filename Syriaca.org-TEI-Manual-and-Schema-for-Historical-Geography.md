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

## `<fileDesc>`
Each `<fileDesc>` element contains (in order) a `<titleStmt>`, an `<editionStmt>`, a `<publicationStmt>`, and a `<sourceDesc>`.

### `<titleStmt>`
The purpose of the title statement `<titleStmt>` is not only to provide the title of the place, but also to identify parties responsible for the creation of a file.  The `<titleStmt>` must contain a `<title>` element which contains the title for this place, with an @xml:lang attribute specifying the language of the title.  The title for each individual place record also has an attribute @level with value “a” to distinguish it from the title of the entire project (e.g. _The Syriac Gazetteer_). The “a” value stands for analytic, which means that the title is part of a larger publication. Every place entry should have a title which includes an English and Syriac place name as a headword. (Headwords are discussed in detail below. These headwords are not necessarily a preferred name for the place. Syriaca.org designates one Syriac and one English “headword” for each place, as a convention to allow users to browse and search entries by alphabetical order.)  This title will not always be unique (e.g. multiple cities named "Seleucia," multiple monasteries of "Mor Zakkay"), but that will not matter since the filename is based on the unique URI.  Thus, the `<title>` for Edessa would be:

``<title level="a" xml:lang="en">Edessa — 
       <foreign xml:lang="syr">ܐܘܪܗܝ</foreign></title>``

Every place record should also have a title specifying that it is part of _The Syriac Gazetteer_, which should look as follows:

``<title level="m" xml:lang="en">The Syriac Gazetteer</title>``

The “m” value indicates that this level is monographic (at the level of the entire project).

The TEI guidelines recommend that the `<titleStmt>` element also indicate who is responsible for this TEI file.  Since `<author>` is typically used for the author of a print or manuscript text which was then encoded in TEI, we avoid the use of the `<author>` element.  Instead, we identify Syriaca.org as the sponsoring institution, as follows:

``<sponsor>Syriaca.org: The Syriac Reference Portal</sponsor>``

Next within the `<titleStmt>` the funding bodies are identified by use of the `<funder>` element.  If multiple funding bodies are relevant, then each one gets a separate `<funder>` element, which are simply listed.  For example, the initial entries of _The Syriac Gazetteer_ were funded by the National Endowment for the Humanities and the International Balzan Prize Foundation, so the funding section looks like this:

``<funder>The National Endowment for the Humanities</funder>  
<funder>The International Balzan Prize Foundation</funder>``

Next the principal researcher is identified using the <principal> element:

``<principal>David A. Michelson</principal>``

The general editors for this domain of Syriaca.org are then listed in successive `<editor>` elements, each with a @role attribute with value “general” and a @ref attribute which points to the @xml:id of the editor within the “editors.xml” document.  The name of the general editor is the content of the `<editor>` element.  The parties responsible for the creation of the initial TEI for this entry are then listed in `<editor>` elements similarly with a @role attribute having value “creator”.  Editors who modify the TEI for a place after it has been created should be listed in `<editor>` elements with @role=”entry-editor”.  There may be duplicates between general editors and either creators or entry editors.  So the editors for the place record for Edessa (http://syriaca.org/place/78) would look as follows:

``<editor role="general" ref="http://syriaca.org/editors.xml#tcarlson">
		Thomas A. Carlson</editor>
	<editor role="general" ref="http://syriaca.org/editors.xml#dmichelson">
		David A. Michelson</editor>
	<editor role="creator" ref="http://syriaca.org/editors.xml#tcarlson">
		Thomas A. Carlson</editor>
	<editor role="creator" ref="http://syriaca.org/editors.xml#dmichelson">
		David A. Michelson</editor>``

Other parties who are responsible for the creation of this TEI place record are then identified individually in `<respStmt>` elements (`<resp>` stands for “responsibility”).  The contents of the `<respStmt>` element are the description of the responsibility wrapped in a `<resp>` element followed by the name of the responsible party contained in a `<name>` element.  The `<name>` element should take a @ref attribute which points to the @xml:id of the editor within the “editors.xml” document.  Additional participants in the creation of the file, for example by entering Syriac or Arabic text, can be given additional `<respStmt>` entries.  In this case, the full `<titleStmt>` of the TEI file containing Edessa might look as follows:

``<titleStmt>
	<title xml:lang="en">Edessa</title>
     	<sponsor>Syriaca.org: The Syriac Reference Portal</sponsor>
     	<funder>The National Endowment for the Humanities</funder>
     	<funder>The International Balzan Prize Foundation</funder>
     	<principal>David A. Michelson</principal>
     	<editor role="general" ref="http://syriaca.org/editors.xml#tcarlson">
		Thomas A. Carlson</editor>
     <editor role="general" ref="http://syriaca.org/editors.xml#dmichelson">
		David A. Michelson</editor>
     <editor role="creator" ref="http://syriaca.org/editors.xml#tcarlson">
		Thomas A. Carlson</editor>
     <editor role="creator" ref="http://syriaca.org/editors.xml#dmichelson">
		David A. Michelson</editor>
     <respStmt>
      	<resp>Initial Barsoum entry creation by</resp>
      	<name ref="http://syriaca.org/editors.xml#dmichelson">
			David A. Michelson</name>
     </respStmt>
     <respStmt>
       	<resp>Data merging, Pleiades and Wikipedia linking, and XML
			by</resp>
           <name ref="http://syriaca.org/editors.xml#tcarlson">
			Thomas A. Carlson</name>
     </respStmt>
     <respStmt>
       	<resp>Syriac description entry by</resp>
        	<name ref="http://syriaca.org/editors.xml#raydin">
			Robert Aydin</name>
     </respStmt>
     <respStmt>
          	<resp>Arabic description entry by</resp>
        	<name  ref="http://syriaca.org/editors.xml#rakhrass">
			Dayroyo Roger-Youssef Akhrass</name>
     </respStmt>
</titleStmt>``

### `<editionStmt>`
The `<editionStmt>` allows the specification of an edition or version number.  When a TEI file is first published online, that edition should be “1.0”.  Subsequent revisions may bump the revision number, either by a whole new version (i.e. to “2.0”) or by a minor version (i.e. to “1.1”).  This is encoded as follows:

``<editionStmt>
       <edition n="1.0"/>
</editionStmt>``

### `<publicationStmt>`
The `<publicationStmt>` is where we identify Syriaca.org as the entity responsible for publishing this information, indicate the date of the most recent edit, and identify the use license (Creative Commons CC-BY).  The identification of Syriaca.org as the responsible entity is accomplished by an `<authority>` element:

``<authority>Syriaca.org: The Syriac Reference Portal</authority>``

The URI for this particular file, as distinct from the URI for the entity described by this record, is encapsulated in an `<idno>` element with @type=”URI”.  In general the URI for this file will be generated by appending “/tei” to the URI for the entity described in this record.  For the example of Edessa (place/78), this looks as follows:

``<idno type="URI">http://syriaca.org/place/78/tei</idno>``

The `<license>` element within the `<availability>` element is used to specify the Creative Commons CC-BY license under which this record is made available.  Some records incorporate information from works under copyright (with permission), a fact which is also indicated in the `<license>` element.  For example, in the case of Edessa, with pointers to the citations of these copyrighted works (see `<bibl>` below):

``<license target="http://creativecommons.org/licenses/by/3.0/">
  <p>Distributed under a Creative Commons Attribution 3.0 Unported License.</p>
  <p>This entry incorporates copyrighted material from the following work(s):
	<listBibl>
		<bibl>
			<ptr target="#bib78-3"/>
		</bibl>
		<bibl>
			<ptr target="#bib78-4"/>
		</bibl>
		<bibl>
			<ptr target="#bib78-5"/>
		</bibl>
	</listBibl>
	<note>used under a Creative Commons Attribution license
		<ref target="http://creativecommons.org/licenses/by/3.0/"/>
	</note>
  </p>
</licence>``

Finally, the date of the record indicates its most recent modification, giving the current date within a `<date>` element.  With the exception of the record URI, the date, and the possible inclusion of a notice regarding other copyrighted material, the `<publicationStmt>` should be identical in all Syriaca.org records.  Here is a complete example for Acre (place/14), which does not incorporate material under copyright elsewhere:

``<publicationStmt>
	<authority>Syriaca.org: The Syriac Reference Portal</authority>
	<idno type="URI">http://syriaca.org/place/14/tei</idno>
	<availability>
		<licence target="http://creativecommons.org/licenses/by/3.0/">
			<p>Distributed under a Creative Commons 
			Attribution 3.0 Unported License.</p>
		</licence>
	</availability>
	<date>2014-01-14-05:00</date>
</publicationStmt>``

### `sourceDesc`
The `<sourceDesc>` element is also a mandatory component of the `<fileDesc>` element.  Its purpose is to indicate the source of the text which is encoded in this file, for library cataloging among other uses.  For _The Gazetteer_, which is not marking up text from a source, the option of indicating that this TEI is “born digital,” should be used:

``<sourceDesc>
 		<p>Born digital.</p>
	</sourceDesc>``

## `<encodingDesc>`
The `<encodingDesc>` element of the `<teiHeader>` is used for indicating aspects of the process of encoding the text.  Although our person and place data are “born digital,” they nevertheless have certain editorial decisions regarding how they have used data derived from print resources, and certain tags available for use in our @syriaca-tags attribute.  Those sorts of details are encoded here.

### `<editorialDecl>`
The first element within an `<encodingDesc>` is the `<editorialDecl>`, which indicates editorial decisions regarding how the source documents were handled.  An `<editorialDecl>` cannot directly contain prose, so a prose description of each editorial decision should be wrapped in a `<p>` element.  References to particular bibliographic entries can have their Syriaca.org URIs wrapped in an `<idno>` for specificity.  The first `<p>` element should contain a pointer to the Syriaca.org documentation.  For example:

``<encodingDesc>
	<editorialDecl>
		<p>This record created following the Syriaca.org guidelines. Documentation available at: <ref target="http://syriaca.org/documentation">
http://syriaca.org/documentation</ref>.</p>
<p>The capitalization of names from GEDSH (<idno type="URI">http://syriaca.org/bibl/1</idno>) was normalized (i.e. names in ALL-CAPS were replaced by Proper-noun capitalization).</p>
<p>The unchanging parts of alternate names from Barsoum (<idno type="URI">http://syriaca.org/bibl/2</idno>, <idno type="URI">http://syriaca.org/bibl/3</idno>, or <idno type="URI">http://syriaca.org/bibl/4</idno>) have been supplied to each alternate.</p>
<p>Names from the English translation of Barsoum (<idno type="URI">http://syriaca.org/bibl/4</idno>) were put in sentence word order rather than fronting a dictionary headword.  Any commas in the Barsoum name in English were removed.</p>
<p>The <gi>state</gi> element of @type="existence" indicates the period for which this place was in use as a place of its indicated type (e.g. an inhabited settlement, a functioning monastery or church, an administrative province).  Natural features always in existence have no <gi>state</gi> element of @type="existence".</p>
		...
	</editorialDecl>
	...
</encodingDesc>``

### `<classDesc>`
The class declaration contains one or more taxonomies defining any classificatory codes used elsewhere in the text. There are various tags which Syriaca.org uses to mark elements for a variety of purposes.   Syriaca.org’s preferred name forms are tagged with “syriaca-headword”, for example.  These tags are represented by `<category>` elements within a `<taxonomy>` element within a `<classDecl>` element after the `<editorialDecl>` element within the `<encodingDesc>`.  Each `<category>` has an @xml:id attribute whose value is the tag.  Within the `<category>` element is a `<catDesc>` element which contains a brief prose description of the category’s purpose.
	For example, the encoding of “syriaca-headword” might look as follows:

``<classDecl>
	<taxonomy>
		<category xml:id="syriaca-headword">
			<catDesc>The name used by Syriaca.org for document titles, citation, and disambiguation. These names have been created according to the Syriac.org guidelines for headwords: <ref target="http://syriaca.org/documentation/headwords.html">http://syriaca.org/documentation/headwords.html</ref>.</catDesc>
		</category>
	</taxonomy>
</classDecl>``

## `<revisionDesc>`
After the `<fileDesc>` element, the final part of the TEI header is the `<revisionDesc>` element, which is used to include a detailed log of which changes have been made to this file, when, and by whom.  Each revision is encapsulated in a `<change>` element, ordered from newest to oldest.  The `<change>` element takes attributes @when and @who which indicate the date of the change and the person who made the change.  The value of @when is a date in “yyyy-mm-dd” format, whereas @who will have the value of an @xml:id attribute from “http://syriaca.org/editors.xml” - the list of editors.  An optional @n attribute whose value is a version number can indicate that this change advanced the version number (given in the `<editionStmt>` within the `<fileDesc>` element).  An optional @target attribute can point to the @xml:id of the particular entry modified.  The contents of the `<change>` element describe the revision that was made.  While there are no TEI requirements for the content, Syriaca.org could adopt a controlled vocabulary of what was done to the modified entry.  A fictional `<revisionDesc>` for Edessa might look as follows:

``<revisionDesc>
   	<change when="2013-04-15" who="http://syriaca.org/editors.xml#ngibson"
		n="1.1" target="#ng">
ADDED: Pleiades coordinates</change>
   	<change when="2013-04-01"
		 who="http://syriaca.org/editors.xml#dmichelson" target="#dam">
FIXED: Ufra to Urfa</change>
   	<change when="2013-03-16" who="http://syriaca.org/editors.xml#tcarlson"
		 n="1.0">
ADDED: teiHeader/revisionDesc</change>
   	<change when="2013-03-15" who="http://syriaca.org/editors.xml#tcarlson">
		ADDED: teiHeader</change>
   	<change when="2013-03-01" who="http://syriaca.org/editors.xml#tcarlson"
		 n="0.1">
CREATED: place</change>
</revisionDesc>``

In this example, later in the document the `<place>` element would contain the following elements with the @xml:id attributes pointed to here:

``<place>
	<!-- … -->
	<placeName xml:id="dam" xml:lang="en" source="#bib78-1">Urfa</placeName>
	<!-- … -->
	<location xml:id="ng" type="gps"
		 source="http://pleiades.stoa.org/places/658457/dare-location">
   		<geo>37.14863 38.786696</geo>
   	 </location>
	<!-- … -->
</place>``

A single change which affected multiple XML elements can include space-separated pointers to multiple @xml:id attributes.  For example:

``<change when="2013-03-16" who="http://syriaca.org/editors.xml#tcarlson" 
		target="#tac1 #tac2 #tac3">
	FIXED: typos in <gi>title</gi> entries within <gi>bibl</gi> elements
</change>``

## Planned Revisions using `<change type=”planned”>` (optional)
In some cases there is work which is planned but not yet completed.  In order to leave a note to future editors that some aspect of the markup has not been completed, but is planned, a `<change>` element is inserted at the beginning of the `<revisionDesc>` in the `<teiHeader>` with @type=”planned”.  A @subtype attribute will be used to provide a machine-extractable identification of this planned revision across multiple place records.

For example, a plan to include Armenian names for those places mentioned in the Armenian translation of the Chronicle of Michael the Great might be represented:

``<change type="planned" subtype="armenian">
	Add Armenian place names from Armenian Michael the Great (Langlois ed.)
</change>``

As a second example, an intention to identify the personal and place names mentioned in the Barsoum descriptions of each place, adding pointers to the Syriaca.org URIs for those people or places, might be indicated as follows:

``<change type="planned" subtype="Barsoum-desc-markup">
	Identify person/place names in Barsoum descriptions, with Syriaca URIs
</change>``

In the future, when a planned revision is executed, the @type and @subtype can be deleted, and the information indicating who completed the revision when (@who, @when) added, to turn the planned revision into a past revision.











