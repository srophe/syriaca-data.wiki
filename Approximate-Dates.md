Sources cited in the Syriac Reference Portal frequently give approximate or estimated dates in a variety of prose formats. In order to enable these approximate dates to be processed as machine-readable data, contributors should translate approximate prose dates into ranges with numeric values which reflect the level of precision in the source document.

In general the following prose conventions will be encoded into numeric values according to the following guidelines:

* Xth century -- use an 100-year range
* X-Yth centuries -- use an 100-year range for each century
* first/second half of Xth century -- use a 50-year range
* early/late Xth century -- use a 50-year range
* mid-Xth century -- use a 50-year range
* first/last quarter of Xth century -- use a 25-year range
* beginning of Xth century -- use a 25-year range at the beginning of the century plus an additional 15-year margin into the previous
* end of Xth century -- use a 25-year range at the end of the century plus an additional 15-year margin into the next

These numeric values may be combined as in the following cases:

* Early to mid Xth Century -- use a 75-year range
* late Xth century to early Yth century -- use a 100-year range across two centuries
* late Xth century to first quarter of Yth century -- use a 50-year range at the end of the century plus an additional 25-year margin into the next

_NOTE:_ The ranges corresponding to approximate dates are not mutually exclusive (e.g. early overlaps with mid), nor should they be, since they are by nature not precise information. Accordingly, we have chosen round numbers to begin and end ranges, e.g. 0400-0450 and 0450-0500. The overlap is intended to reflect the imprecision of "first half of the fifth century" which a human author may not intend to end precisely in 0449.

# _Circa_, ?, _Floruit_, etc.
For dates whose ambiguity has been emphasized by the use of “_circa_”, “?”, or similar wording, contributors should add additional margins of 15, 25, or 50 years to the dates (contributors may use their discretion in proportion to the size of the date ranges and the uncertainty of the date). Thus “_circa_ Xth century” would be rendered as an 200 year range with 50-year margins on either side of the century in question. _Floruit_ dates should be considered in this same class of highly ambiguous dates. Accordingly a _floruit_ date of “_fl._ Xth century” should be rendered as an 200-year range, even though the subject is not likely to have flourished for 200 years. Given the highly ambiguous nature of dates in ancient and medieval sources, our editorial preference is to avoid creating a level of precision not supported by the sources.

# Exceptions for Precise Dates
These guidelines do not apply when a more precise range for a date is known (e.g. between years x and y). In such a case, these specific years should be used instead of the above ranges.

In general, approximate dates will be encoded into TEI using the @not-before and @not-after attributes (which corresponds to _terminus ante/post quem_). In cases where specific dates are known or where a choice of date is more appropriate than a range, the @when attribute and multiple `<date>` elements may be used.

# Examples:
| Prose Description | Not-Before Date | Not-After Date | Notes |
| ------------------ | --------------- | -------------- | -------|
| 4th century | 0300 | 0400 | Full century. |
| 4th century? | 0250 | 0450 | Question mark shows greater uncertainty. |
| probably 4th century | 0250 | 0450 | "Probably" shows greater uncertainty. |
| first half of 5th century | 0400 | 0450 | |
| second half of 6th century | 0550 | 0600 |
| probably 2nd half of 9th cent. | 0825 | 0925 | "Probably" shows greater uncertainty. |
| mid-7th century | 0625 | 0675 | |

