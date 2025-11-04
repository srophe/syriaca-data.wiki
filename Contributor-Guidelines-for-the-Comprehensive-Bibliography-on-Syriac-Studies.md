This page provides documentation for contributors to _[The Comprehensive Bibliography on Syriac Studies (CBSS)](https://syriaca.org/cbss)_. Creation and management of records is accomplished through the [Zotero Library](https://www.zotero.org/groups/4861694) for CBSS. Contribution to CBSS requires a Zotero user account, as well as prior approval of the editors.

# Item Types

Each record in CBSS must have an `Item Type`, of which the following are most common:
- Book: used for monographs, including collected volumes
- Book Section: used for book chapters or individual papers published in a collected volume
- Journal Article: used for articles in academic journals and other serial publications, including book reviews (though see the [Book Review section](#additional-guidelines-for-book-reviews) for additional details)
- Thesis: used for doctoral dissertations and other theses submitted as part of degree requirements, both published and unpublished (i.e., archived in an institutional repository)

Other item types may be used, but these are much less common and not recommended:
- Datasets: used, for example, for the [Pleiades Gazeteer](http://syriaca.org/cbss/NAA6P8IX), a geographic dataset of historical places
- Encyclopedia Article: this item type is virtually identical to "Book Section", which is the preferred type to use for articles in an encyclopedia.
- Web Page: this item type should be used sparingly, and only in consultation with the CBSS editors. In general, web pages are not included as sources in CBSS.

# Titles

All item types require a title, which should be entered in the `Title` field. The full publication title should be provided.

The title should be capitalized according to the capitalization rules for the language in which the title is expressed. For instance, English titles follow title case (e.g., "The Council of Chalcedon and the Syriac Orthodox Church: Efforts of Reconciliation 451–631") while many European languages use sentence case (e.g., "Le christianisme chinois du haut Moyen Âge: recherche historique, philologique et théologique sur les textes chrétiens chinois du VII<sup>e</sup> au X<sup>e</sup> siècle").

The `Short Title` field may be used to provide an abbreviated form of the title, but this is entirely optional.

## Language Field

The language in which the title is expressed should be recorded in the `Language` field. The language should be recorded using [ISO 639 Language Codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes), with two-letter (639-1) codes preferred.

CBSS has re-purposed this field to record the title's language, rather than the language(s) of the publication itself. This is a pragmatic decision to facilitate the automatic creation of a formatted citation string on export from Zotero, where the `Language` field is used to control which title capitalization style is used.

Publication language is recorded in the [Extra field](#the-extra-field), on which see below.

## Book Title (Book Sections) and Publication (Journal Articles) Fields

For Book Section and Journal Article type records, the `Title` field should be the title of the article or section. In the case of a book chapter, the title of the monograph should be entered in the `Book Title` field; likewise, for a journal article, the journal's title should be entered in the `Publication` field.

# Creators (Author, Editor, Translator, etc.)

The names of the item's creators should be entered in one of the creator fields:
- `Author`: Used for the primary intellectual contributor(s) of a given item
- `Editor`: Used both for the editor of a collected volume (e.g., Daniel King for _The Syriac World_) or the editor of a primary source text
- `Translator`: Used for the person(s) who translated a primary source text, as well as for a modern text into another language
- `Contributor`: Used when a person's contribution cannot otherwise be categorized, but still should be credited

For some records, the same individual should be recorded in multiple categories, such as when the same individual prepared both an edition and translation of a primary source text, or is the author of a chapter in a book for which they also served as editor.

Zotero permits two modes of recording contributor names: two-field (surname, given name); or single-field (full name). The two-field mode is preferred (Brock, Sebastian P.), but the one-field mode may be used where division of a name into surname and given name is impractical.

# Publication Information and Bibliographic Scope

The publication year should be recorded in the `Date` field.

For books and book sections, the `Publisher` and `Place` should be used to record the publisher's name and place of publication, respectively.

## Volumes and Issues

For journal articles, record the volume number in which the article appears in the `Volume` field. The `Issue` field may be used to provide the issue number. For journals whose pagination is continuous across issues of the same volume, this field is optional. However, if pagination restarts for each issue, the `Issue` field is required.

For multi-volume books, or book sections appearing in those books, the `Volume` and `# of Volumes` field may be used to record that volume information.

## Pages (Book Sections and Journal Articles)

For book sections and journal articles, record the page range for the item in the `Pages` field. Do not abbreviate the page range, i.e "285-287" rather than "285-7".

If an item appears across multiple, non-contiguous ranges _within the same publication_, separate ranges with a comma: "285-287, 309-320". Items appearing in parts across multiple publications (e.g., volumes or issues of a journal), create multiple items, which can be linked together using properties in the [Extra](#the-extra-field) field. 

## Series

Books belonging to a series should record the name of the series in the `Series` field. If applicable, the item's number in that series may be recorded in the `Series Number` field.

## Editions

Edition information may optionally be recorded in the `Edition` field. Such information should only be included when it might help an eventual user distinguish between two otherwise identical items. Common cases would be the publication of a revised and/or expanded edition of a previously-published work. Linking between reprints and alternate editions of a given bibliographic item may be accomplished using the [Extra](#the-extra-field) field.

# Identifiers and URLs

Where possible, we recommend including one or more unique identifiers
- `ISBN`: Available for book and book section type items
- `DOI`: Available for journal articles
- `ISSN`: Available for journal articles (though note that this identifier is for the journal itself, not for individual articles)
- Additional [Extra](#the-extra-field) field keys may also be used
	- `OCLC`: The OCLC number, to connect the record to its match in the [WorldCat catalogue](https://search.worldcat.org/)
	- `DOI`: Zotero does not include this field for books and book sections, though these increasingly have received DOIs. In such cases, use this key in the extra field

The `URL` field may also be used to include a Uniform Resource Locator (URL) for the item. For CBSS, please only use stable or permanent links (i.e., permalinks). Preferred sources include:
- JSTOR Stable links
- HathiTrust catalogue URLs
- Archive.org URLs

# Additional Guidelines for Book Reviews

In general, book reviews should be treated like any other Journal Article, with the following additional considerations.

Some book reviews include a specific title, however many simply list a citation of the book under review. In these latter cases, contributors should construct a title as follows: "Review of Author Name. Book Title", e.g. "Review of Agnes Smith. The Sinaitic Syriac Gospels".

A book review's `Extra` field should also include the following key: value pairs (cf. [Extra](#the-extra-field) for more information regarding the use of this field),
- `ReviewOf: ` followed by the CBSS URI for the book being reviewed, e.g. `ReviewOf: http://syriaca.org/cbss/QWAFN2IA`
	- This property can be repeated on multiple lines of the `Extra` field if a book review covers multiple publications
- `Type: review-book`: this line will override the selection of "journal article" as the item type with the more specific "book review" item type

# Thesis Item Types

Thesis items, used for both doctoral dissertations and other degree-required theses, share many of the above conventions with the following exceptions/additions.

The `Type` field should include the associated degree information, e.g. "Ph.D. dissertation" or "Thèse de doctorat".

The `University` and `Place` fields should include the name of the institution where the degree was completed, and its location, respectively.

Where possible, the `URL` field should provide a stable link to the corresponding record in the Institutional Repository wherein the thesis was deposited.

# The Extra Field

While Zotero's fields cover the vast majority of bibliographic metadata in CBSS, there remain some limitations. Following Zotero's own recommendations, these gaps are filled via the `Extra` field. For CBSS, this field primarily facilitates the Linked Data practices of CBSS.

The general structure of the extra field is a new-line separated list of key: value pairs. That is, each line contains the name of a field (the key), a colon+space (": "), and the value of that field. The same key can be repeated if it corresponds to multiple values (e.g., a review article reviews more than one book) The following example shows four key: value pairs:
```
ZoteroURI: https://www.zotero.org/groups/4861694/items/7RZQGQPI
SyriacaURI: http://syriaca.org/cbss/7RZQGQPI
ReviewOf: http://syriaca.org/cbss/43972F4K
Type: review-book
```
The set of permitted keys in the `Extra` field can be divided into several categories, the largest of which is those related to the Linked Data features of CBSS. Additional keys facilitate recording information about the publication languages of a given item, while others are used for overriding the default Zotero field configurations for a given item type. Each set are described below, though the list of fields is subject to expansion to meet new needs as the project develops.
## Extra Field Keys for Linked Data

The largest set of extra field keys facilitates linkages between records. These all take a CBSS URI as their value.

- `ZoteroURI`: The unique identifier for the Zotero record provided by Zotero. Of the form, `https://www.zotero.org/groups/4861694/items/7RZQGQPI` (where "7RZQGQPI" is unique to each item in the Zotero library)
- `SyriacaURI`: The unique identifier for the CBSS record provided by Syriaca.org, which is based on the item key from Zotero. Of the form: `http://syriaca.org/cbss/7RZQGQPI`. This URL will also resolve to the HTML view of the CBSS record on Syriaca.org.
- `deprecated`: Contains the Zotero or CBSS URI of the record which this item is replacing. This facilitates the redirects from the deprecated URIs to their replacements. This field is repeatable if the same record replaces multiple deprecated items.
	- The deprecated record will be tagged with a `_deprecated` tag.
- `ReviewOf`: Used for book reviews to point to the URI of the item which it reviews. This field is repeatable if the review article reviews multiple books.
- `PartOf`: Used to link, e.g., individual volumes to the multi-volume work of which it forms part.
- `CompanionWith`: TBD
- `Continuation`: Used to link multi-part journal articles that span multiple issues or volumes. Each part should link to the part that proceeds and/or succeeds it using this key. Repeatable, e.g. if a part has both a proceeding and succeeding part.
- `ReprintOf`: Used to link reprints to the items that represent their initial publications
- `AlternateEditionOf`: This key is used for cases of significant revision that occurred between editions (as opposed to `ReprintOf`) and for linking digital and print editions of the same resource.

## Extra Field Keys for Publication Language

As noted above (under [Language Field](#language-field)), the `Language` field is reserved for the language in which the item's title is expressed. To record information about the languages attested in the publication itself, the following extra field keys are available:
- `PubLang`: Record the language(s) attested in the publication using the [ISO 639 Language Codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes), with two-letter (639-1) codes preferred. Separate multiple codes with a comma (without a space), e.g. `en,syr`
- `LangNote`: Additional context about the languages used may be included here in a human-readable format, e.g. "Syriac with facing German translation, Latin preface".

## Extra Field Keys for Overriding Zotero Defaults

As noted elsewhere, above, certain extra field keys can be used to override the default Zotero field configurations. CBSS makes use of the following:

- `Type`: For book reviews, the `Item Type` field should be "Journal Article", while the extra field key should be "review-book".
- `DOI`: Zotero does not include this field for book or book section items, even though these types of items increasingly have associated DOIs. As needed, the `DOI` field can be used to record this information for book or book sections.

# Zotero Tags

Contributors who import records from another library, or who make use of Zotero connector plugins to scrape metadata from web pages, should ensure that they turn off automatically-generated tags (see [Automatic Tags](https://www.zotero.org/support/collections_and_tags#automatic_tags) in Zotero documentation for instructions on turning these off).

The primary use of Zotero tags is to provide subject classification of the items contained therein. At present, contributors **should not** add subject tags to items they contribute without consulting the CBSS editors.

A few additional tags are used for the CBSS editorial workflow:
- `_deprecated` used to mark records that have been deprecated and replaced. The replacing record will link back to this deprecated record using the extra field key `deprecated` to facilitate URI redirects.
- `!Review` is used to mark records which the editors need to review prior to export and publication to the CBSS web application.

# Additional Guidelines

## Related Items

Zotero does include a feature to "relate" two or more items together. However, the CBSS editors have opted not to use this feature for two primary reasons. First, these record relations are unstable and not maintained should we have to migrate CBSS to a different Zotero library. Second, there is no way at present to classify these relations beyond a mere assertion that two items are 'related'. As such, the editors have chosen to use the [Extra](#the-extra-field) field to record item relations, classifying them as needed.

## Zotero Library Collection and Sub-Collection Structure

The Zotero library contains multiple collection and sub-collection folders with which a given item may be associated. These collections primarily serve to track the provenance of imports and contributions, by associating them with a particular project. Contributors should consult with the CBSS editors regarding which collections to use for their contributions.

Most external contributions to the CBSS Zotero library are made to serve the citation needs of a collaborating project with Syriaca. The [CBSS collection](https://www.zotero.org/groups/4861694/a_comprehensive_bibliography_on_syriac_studies/collections/P4VVZ7P6). however, is reserved for items reviewed by the CBSS editors and approved for subject classification and inclusion in the core dataset of CBSS. Contributors should not add items to this collection without prior approval by the editors.