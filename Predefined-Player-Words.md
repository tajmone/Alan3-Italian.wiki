# Alan's Predefined Player Words


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [About Predefined Player Words](#about-predefined-player-words)
- [Changing The Predefined Player Words](#changing-the-predefined-player-words)
- [Alan Source Code References](#alan-source-code-references)

<!-- /MarkdownTOC -->

-----

# About Predefined Player Words

From Alan's _Reference Manual_, "Appendix E: Predefined Player Words":

> Alan defines a set of words for the player to use, which are required for the syntax variations described in _Player Input_ on page 164. These words are available even without any declarations at all in the game source. Some of these might conflict with, or complement, words defined in the source. The lists below contain those player words for the currently defined languages.

<!--
Reference Manual | 2017/02/05 | Alan 3.0beta5
PDF p.226 (book page: 231) 
-->

The follwing table resumes the predefined _player words_ of the supported languages:


| language |         ALL         |      AND      |        BUT        |     THEM     |            NOISE             |
|----------|---------------------|---------------|-------------------|--------------|------------------------------|
| English  | `all`, `everything` | `and`, `then` | `but`, `except`   | `them`       | `go`, `the`                  |
| Swedish  | `alla`, `allt`      | `och`         | `förutom`, `utom` | `dem`, `dom` | `gå`                         |
| German   | `alles`             | `und`         | `ausser`          | `sie`        | `das`, `der`, `die`, `gehen` |

# Changing The Predefined Player Words

The predefined player words are hardcoded into Alan (see below), and currently there is no way to redefine them.

> __NOTE__ — On Alan's planning board there are currently two proposals to overcome this limitation and allow using unsupported languages without having to edit and recompile Alan source files:
> 
> 1. Implementing a `NEW` clause to (re)define new player words. <sup>([Pivotal #3991234])</sup>
> 2. Via external translation files. <sup>([Pivotal #3991235])</sup>

# Alan Source Code References

These player words are hardcoded into Alan, and their definition can be found in [`compiler/wrd.c`][wrd.c:182] (182–226):

[wrd.c:182]: https://bitbucket.org/alanif/alan/src/master/compiler/wrd.c?at=master&fileviewer=file-view-default#wrd.c-182 "View the source file on Bitbucket"

```c
/*======================================================================

  prepareWords()

  Prepare the dictionary by inserting some words dependent on the
  selected language, for example.

*/
void prepareWords(void)
{

    /* Enter some words in the dictionary. Predefined pronouns are added
       to the classes, not here */
    switch (opts[OPTLANG].value) {
    case L_ENGLISH:
        newWord("go", NOISE_WORD, 0, NULL);
        newWord("them", THEM_WORD, 0, NULL);
        newWord("except", EXCEPT_WORD, 0, NULL);
        newWord("but", EXCEPT_WORD, 0, NULL);
        newWord("and", CONJUNCTION_WORD, 0, NULL);
        newWord("all", ALL_WORD, 0, NULL);
        newWord("everything", ALL_WORD, 0, NULL);
        newWord("then", CONJUNCTION_WORD, 0, NULL);
        break;
    case L_SWEDISH:
        newWord("gå", NOISE_WORD, 0, NULL);
        newWord("dem", THEM_WORD, 0, NULL);
        newWord("utom", EXCEPT_WORD, 0, NULL);
        newWord("förutom", EXCEPT_WORD, 0, NULL);
        newWord("och", CONJUNCTION_WORD, 0, NULL);
        newWord("allt", ALL_WORD, 0, NULL);
        newWord("alla", ALL_WORD, 0, NULL);
        break;
    case L_GERMAN:
        newWord("gehen", NOISE_WORD, 0, NULL);
        newWord("sie", THEM_WORD, 0, NULL);
        newWord("ausser", EXCEPT_WORD, 0, NULL);
        newWord("und", CONJUNCTION_WORD, 0, NULL);
        newWord("alles", ALL_WORD, 0, NULL);
        break;
    default:
        SYSERR("Unrecognized language", nulsrcp);
        break;
    }
}
```




<!-- Pivotal #3991234 » Language texts in external files  -->

[Pivotal #3991234]: https://www.pivotaltracker.com/n/projects/92303/stories/3991234 "View it on Pivotal Tracker"

<!-- Pivotal #3991235 »  How to handle special dictionary entries in unsupported languages? -->

[Pivotal #3991235]: https://www.pivotaltracker.com/n/projects/92303/stories/3991235 "View it on Pivotal Tracker"
