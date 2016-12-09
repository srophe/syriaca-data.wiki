# Definition
***A literary tradition (instance of syriaca:LiteraryTradition) is a type of work record which groups together multiple works so closely associated that they are often not distinguished from one another.*** This may include different recensions of a work or different tellings of a narrative, and so on. 

# Examples
* **[Alexandra (literary tradition)](http://syriaca.org/work/2057)** groups together four hagiographical works (http://syriaca.org/work/410, http://syriaca.org/work/633, http://syriaca.org/work/634, and http://syriaca.org/work/635) about the person [Alexandra](http://syriaca.org/person/1573), each of which has somewhat different incipits and explicits and is represented in different manuscripts and editions. 
* **The Bible** is a literary tradition containing the Peshitta and Syro-Hexapla translations, which are themselves literary traditions.

# Usage
## Requirements for Creating a Literary Tradition Record
A record should be created for a literary tradition only when there are already one or more work records that will be related to it. (See [[Relating Works to Literary Traditions|relating-works-to-literary-traditions]] below.)

## Designating a Literary Tradition
@type
title

## Relating Works to Literary Traditions

## Search and Browse Behavior

Literary Tradition

Work B (text of whole manuscript) syriaca:isPartOfTradition Work A (tradition) 
Work C (text of Paul's translation only) dct:isPartOf Work B

Cannot have a tradition without a constituent part
Works and traditions can each contain each other 
Biblical books could each get a tradition that groups P, LXX, etc.
3 types of work URIs - literary traditions, texts part of literary traditions, and texts not part of lit. traditions. Default searches only hit on types 1 and 3. 
use type="syriaca:LiteraryTradition"
syriaca:isExampleOfTradition instead of syriaca:isPartOfTradition