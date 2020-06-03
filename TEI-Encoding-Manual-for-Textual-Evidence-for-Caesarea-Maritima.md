# Table of Contents

[Overview](#overview)

[Standards and Controlled Vocabularies](#standards-and-controlled-vocabularies)

[Components of the XML Description of the Testimonium](#components-of-the-xml-escription-of-the-testimonium)
# Overview

This module is based on the Srophé Corpus App

Each <abbr title="Text Encoding Initiative">TEI</abbr> file is an XML description of an ancient testimonium (attestation) referring to Caesarea Maritima or a sub-location in the site. Each file has a <abbr title="Uniform Resource Identifier">URI</abbr> for the TEI XML file (eg. caesarea-maritima.org/testimonia/23/tei) and also a URI for the for the conceptual entity of the testimonium (caesarea-maritima.org/testimonia/23).

The `<tei:teiHeader>` element describes the XML file. The `<tei:body>` element describes the intellectual concept that is the testimonium. The primary exception to this distinction is that the `<tei:profileDesc>` in the header is also used to describe the conceptual text that is the testimonium.

# Standards and Controlled Vocabularies

Authors of testimonia are identified with URIs from [The Virtual International Authority File](http://viaf.org). When multiple VIAF URIs exist, preference has been given to VIAF record linked to the Library of Congress authority file. The only exception to this will be in preference for forms of names with disambiguating epithets, for example, “Luke the Evangelist” (https://viaf.org/viaf/305863610/) to identify the author of the book of Acts. 

Geographic locations are identified with URIs from [Pleiades: A Gazetteer of Past Places](https://pleiades.stoa.org/docs).

When possible, textual works have been cited using URNs according to the [Distributed Text Services system](https://distributed-text-services.github.io/specifications). Additional identifiers have been adopted from the systems used by the [Perseus Digital Library](http://www.perseus.tufts.edu/hopper), [Syriaca.org](http://syriaca.org), and other relevant authority systems such as [WorldCat Identities](https://worldcat.org/identities/) or [OCLC numbers](https://www.worldcat.org/).

Bibliographic items will be defined using [WorldCat Identities](https://worldcat.org/identities/) or [OCLC numbers](https://www.worldcat.org/) when practical. All citations will also have a local caesarea-maritima.org URI and a [Zotero database identifier](https://www.zotero.org/).

Dates will use [ISO 8601 standard](https://www.iso.org/iso-8601-date-and-time-format.html).

Languages will use ISO 639-1, 639-2, and 639-3 following best practices of the [TEI guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/index.html).

# Components of the XML Description of the Testimonium

The following section overviews the types of information used in the XML file to describe the ancient testimonium. Most of these components will reside in the TEI:body, however, as noted above some aspects which describe the conceptual text that is the testimonium will appear in the TEI:profileDesc in the header. No such distinction between elements of the TEI:body and those of the TEI:profileDesc has been made in the following list.

A Caesarea-Maritima.org Testimonium URI describing the intellectual conceptual entity of the testimonium (e.g., caesarea-maritima.org/testimonia/23).

A CTS URN describing the work, including passage reference where applicable, in which the conceptual entity of the testimonium is found (henceforth, the Work).

A standardized title of the Work.

The author of the Work, if known, employing VIAF URIs as per the Testimonia Standards, above.

Date or approximate range of dates of composition of the Work, if known, using the ISO-8601 standard. Date/date range should be encoded for both human and machine reading.

Language in which the Work was originally composed.

Location where the Work was originally composed, if known, identified using Pleiades URIs.

An abstract or brief description of the testimonium. At its most basic, this description will include the place names attested in the testimonium as well as the author, title, and cited section of the Work. For example, “The place names, Καισάρεια and Στράτωνος πύργον are attested in Antiquitates Judaicae, 14.4.4 of Flavius Josephus.” 

Place names should be identified using Pleiades URIs; authors should be identified with VIAF URIs, and the title and cited range of the work should be identified with CTS URNs.

The abstract may include more editorial information if required, e.g., “The unnamed port city referred to in Evagrius' Historia ecclesiastica 4.7 is most likely Caesarea Maritima, though scholars dispute this attestation.”

Brief quotations from editions, and where possible translations, of the Work.

Bibliographic citations sourcing the quotations from editions and translations, as well as any other assertions made about the testimonium. These citations should refer to the Caesarea-Maritima.org Bibliography Module.

The CTS URNs identifying the source of the quotations from editions and translations of the Work will have been included in the corresponding record in the bibliography module. Those URNs, however, will only specify to the ‘work id’ level - that is, identifying the text group, work, and edition/translation/exemplar. As such, each bibliographic reference on a testimonium record needs to point to the bibliographic record via Caesarea-Maritima.org Bibliograhy URI (in an empty tei:ptr[@ref=”$biblUri”], and also needs to specify a passage reference as a tei:citedRange[@unit=”CTS-passage”].
