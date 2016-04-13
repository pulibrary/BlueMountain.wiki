Example of a constituent-level MODS in the documentation (GitHub):

https://github.com/pulibrary/BlueMountain/wiki/Reference#623-relateditem-typeconstituent


1. Correct title info

a) Make sure spelling and title are correct. Take out any extra punctuation.

 <relatedItem type="constituent" ID="c003">
	    <titleInfo lang="eng">
	      <title>Lake</title>
	    </titleInfo>

b) Create sub-headlines where necessary.

<titleInfo lang="eng">

<nonSort>THE</nonSort>

<title>ARTIST AND NATURE</title>

<subTitle>An Extract translated from the Conversations of Goethe as recorded by Eckermann</subTitle>

</titleInfo>


c) Confirm that there are no headlines called "Untitled," but rather "Untitled text" and "Untitled Image." (there may be a difference between Verdian and the METS file. Ignore Veridian).

d) Table of contents should be a constituent; It there is no title, create title "Table of Contents."


2. Correct name of creator & add VIAF ID

a) Make sure spelling is correct. Take out any extra punctuation.

<name type="personal">
	      <displayForm>Bayard Boyesen</displayForm>
	      <role>
		<roleTerm type="code" authority="marcrelator">cre</roleTerm>
	      </role>
	    </name>


b) If translator, "role" should be

<roleTerm type="code" authority="marcrelator">trl</roleTerm>


c) If collective authorship (such as editorial board, etc.) change "personal" to "corporate" name type:

<name type="corporate">


d) Add the VIAF ID

How to add a VIAF ID

    Find the ID in VIAF: http://viaf.org/
    Copy the "permalink" and paste it into the MODS record

 <relatedItem type="constituent" ID="c004">
        <titleInfo lang="eng">
          <title>Brooklyn Bridge</title>
        </titleInfo>
        <typeOfResource>still image</typeOfResource>
          <name type="personal" authority="viaf" authorityURI="http://viaf.org" valueURI="http://viaf.org/viaf/34573018">
                <displayForm>Joseph Stella</displayForm>
            <role>
                    <roleTerm authorityURI="http://www.loc.gov/marc/relators/">cre</roleTerm>
               </role>
          </name>
        <part>
          <extent unit="page">
        <start>4</start>
          </extent>
        </part>
        <genre type="CCS">Illustration</genre>
      </relatedItem>

Notes

    Illustrators, authors, artists, etc. should be "cre"
    If there is a mistake in marking constituents, flag them
    Artistic covers (such as Broom) are usually marked as illustrations
    Punctuation can be ignored
    If something is all caps, lower-cap it
    Follow best practices according to AACR2 standards for transcribing titles and subtitles (Hunger : a Dublin story)



3. Extent

Check <extent> and change a <list> to <start> and <end>

Change <list>1-2</list> to <start>1</start> <end>2</end>


4. Structure

Confirm that constituents are structured correctly. Is each article/image it's own "constituent"? Are they embedded properly? If not, create a ticket, and add the "Structure" tag. Do not change the ID number. Assign the ticket to Cliff or Natasha.


5. Parse image captions:

Currently, all image metadata is in the "title" field. Separate out creator title, and other metadata (zone as "Caption"). Correct OCR if necessary.


Example:

<relatedItem type="constituent" ID="c009">

          <titleInfo lang="pol">

        <title>ILUSTRACJA DO „ZAGADNIEŃ WSPÓŁCZESNEJ ARCHITEKTURY" LEONA CHWISTKA (CZĘŚĆ 111. ZAGADNIENIE KONSTRUKCJI)</title> </titleInfo>

          <typeOfResource>still image</typeOfResource>

          <part>

        <extent unit="page"> <start>17</start> </extent>

          </part>

          <genre type="CCS">Illustration</genre>

        </relatedItem>


Should be:

<relatedItem type="constituent" ID="c009">

          <titleInfo lang="pol">

        <title>ILUSTRACJA DO „ZAGADNIEŃ WSPÓŁCZESNEJ ARCHITEKTURY"</title>

          </titleInfo>

<name type="personal">
	      <displayForm>LEONA CHWISTKA</displayForm>
	      <role>
		<roleTerm type="code" authority="marcrelator">cre</roleTerm>
	      </role>
	    </name>


<note type="caption"> CZĘŚĆ 111. ZAGADNIENIE KONSTRUKCJI) </note>

          <typeOfResource>still image</typeOfResource>

          <part>

        <extent unit="page">

          <start>17</start>

        </extent>

          </part>

          <genre type="CCS">Illustration</genre>

        </relatedItem>