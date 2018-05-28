Welcome to the Alan3-Italian project's Wiki!

I use the Wiki to gather some notes and links to resources relating to my translation work of the Alan 3 [Standard Library] to Italian. Hopefully, these notes might also be useful to others who are planning to translate another IF system to Italian, or the Alan StdLib to another locale.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Alan and The Standard Library](#alan-and-the-standard-library)
    - [Alan IF](#alan-if)
    - [Alan Standard Library](#alan-standard-library)
- [Referenced Italian Implementations](#referenced-italian-implementations)
    - [Inform 6](#inform-6)
    - [Inform 7](#inform-7)
- [Referenced Documentation](#referenced-documentation)

<!-- /MarkdownTOC -->

-----

# Alan and The Standard Library

Some quick info about Alan and its StdLib...

## Alan IF

- https://www.alanif.se/
- https://bitbucket.org/alanif/alan

From [IFWiki]'s [Alan page]:

> An acronym for __Adventure LANguage__, Alan is an authoring system designed to make it easier for people unfamiliar with programming to write IF, or text-adventure games. It was created by Thomas Nilsson and Göran Forslund in 1985 and is continuously updated and maintained by Thomas Nilsson.


From the [Alan website]:

> Alan consists of a programming language and a set of tools to support working in that language to create games. The tools include a compiler, various flavours of runners/interpreters, a completely integrated development environment, a map generator and more.
> 
> Alan is in the final stages in moving towards version 3, and has entered beta state. \[...\] Alan V3 is now ready for supported production work.


## Alan Standard Library

- https://www.alanif.se/information/library
- https://github.com/AnssiR66/AlanStdLib (new official repo)
- https://bitbucket.org/alanif/alanlib

Written by Anssi Räisänen. Current version: v2.1.

The _Alan Standard Library_  is a set of preprogrammed basic verbs and classes to start building your own adventures. The standard library is not included with the ALAN programming system and must be downloaded separately.

- https://github.com/AnssiR66/AlanStdLib


# Referenced Italian Implementations

During my translation work, I'm studying the source files of the Inform 6 and Inform 7 Italian libraries/extensions, as a reference guide to how the English grammar was adapted to cover Italian linguistic differences, as well as trying to use a consistent choice of how verbs, nouns and messages are rendered.

I've uploaded to this Wiki the relevant source files of the Italian libraries which I'll be referencing in my notes:

## Inform 6

__Infit__ (Italian Inform Library) by Giovanni Riccardi, v2.5:

- [`italian.h`][italian.h] — The Inform Language Definition File for Italian.
- [`italiang.h`][italiang.h] — The Italian Grammar File.

## Inform 7

__Italian Language__ by Massimo Stella (and Leonardo Boselli), version `2/140814`, for Inform 7 build `6L38`:

- [`Italian-Language__6L38.i7x`][Italian.i7x]

For more details on these files, and their license terms, see the [Inform Italian] page.

# Referenced Documentation

In these pages I also reference and quote the following documents and articles:

- "[English versus Italian]" — by Max Bianchi, 2007.
- *[The Inform Designer's Manual]* (4th Ed) — by Graham Nelson, 1994–2001; 572pp. Aka *DM4*.


<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

[Alan website]: https://www.alanif.se/ "Visit Alan official website"
[Alan page]: http://www.ifwiki.org/index.php/Alan "View the full article on IFWiki"
[IFWiki]: http://www.ifwiki.org "Visit IFWiki.org, the Interactive Fiction Wiki"

[Standard Library]: https://github.com/AnssiR66/AlanStdLib "Visit the official GitHub repo of Alan Standard Library"

<!-- External Docs -->

[English versus Italian]: http://www.tads.org/xlat3/En_vs_It.htm "Read Max Bianchi's article 'English versus Italian' (2007)"

[The Inform Designer's Manual]: http://inform-fiction.org/manual/html/index.html "Read 'The Inform Designer's Manual' online (4th Ed, 2001)"

<!------------------------------- SOURCE FILES ------------------------------->

[italian.h]: ./italian.h "Inform 6 Infit library, by Giovanni Riccardi: 'italian.h'"
[italiang.h]: ./italiang.h "Inform 6 Infit library, by Giovanni Riccardi: 'italiang.h'"
[Italian.i7x]: ./Italian-Language__6L38.i7x "Inform 7 Italian by Massimo Stella"

<!-------------------------------- WIKI PAGES -------------------------------->

[Inform Italian]: ./Inform-Italian

