# Alan's Predefined Player Words

Predefined Player Words are a list of hardcoded words which are treated specially by the parser when encountered in the player's input.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [About Predefined Player Words](#about-predefined-player-words)
- [Changing The Predefined Player Words](#changing-the-predefined-player-words)
- [Player Words and i18n](#player-words-and-i18n)
    - [Italian Player Words](#italian-player-words)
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
| English  | `all`, `everything` | `and`, `then` | `but`, `except`   | `them`       | `go`, _`the`_\*                  |
| Swedish  | `alla`, `allt`      | `och`         | `förutom`, `utom` | `dem`, `dom` | `gå`                         |
| German   | `alles`             | `und`         | `ausser`          | `sie`        | `das`, `der`, `die`, `gehen` |

> __`the`\* WARNING__ — Contrary to what stated in Alan's _Reference Manual_, __`the` _is not_ a NOISE WORD__ (as can be seen from Alan source code below).
> 
> This wrong information has led me to go round in circles for over a week, because I was attempting to create synonyms for `'the'` and getting the following compiler error:
> 
> ```
> 321 W : Synonym target word 'the' not defined.
> ```
> 
> I had then jumped to the (erroneous) conclusion that the hardcoded Player Words (or some of them) could not localized by creating synonyms with their Italian equivalents, and that these were being handled opaquely by the compiler and that there would be no other solution to the problem except by adding Italian as a new supported language fully hardcoded in Alan source files.
> 
>  But when I tried to create a synonym for `go`, and succeeded, I realized that the problem was due the fact that `the` is _not_ a NOISE WORD, and that indeed _it is possible_ to create custom synonyms for all the Player Words.
>  
>  Unfortunately, the Appendix sections dealing with localizing Alan to other languages are yet in TBD stage, and Player Words are currently not documented in depth, so we have to gain insight by testing them in compiled adventure files, or by looking at the Alan source code — the latter being the safest approach, because as seen with the noise word `the`, the Manual doesn' always reflect the current state of the language. 


# Changing The Predefined Player Words

The predefined player words are hardcoded into Alan (see below), and currently there is no way to redefine them; but you can create synonyms for them.

> __NOTE__ — On Alan's planning board there are currently two proposals to overcome this limitation and allow using unsupported languages without having to edit and recompile Alan source files:
> 
> 1. Implementing a `NEW` clause to (re)define new player words. <sup>([Pivotal #3991234])</sup>
> 2. Via external translation files. <sup>([Pivotal #3991235])</sup>


# Player Words and i18n

If you're localizing Alan to another language, your main concern is that none of the predefined Player Words conflict with other meaningful words in the language you're targetting. 

By default, Alan uses English as the base language, unless you explicitly specify another language via `OPTIONS`. If one of the English Player Words should conflict with the target language you're targetting (in your own adventure, or if translating the Standard Library to that locale), you can always switch to another supported languages as the base language (ie, Germaan and Swedish) — after all, you're going anyway to create synonims for the Player Words to enable their use in the target language, and you'r also going to translate the system messages, therefore it doesn't really matter which language you use as a base language since in the final adventure it won't be exposed to the player.

## Italian Player Words

Implementation of Player Words in Italian is handled in the [`lib_supplemento.i`][lib_supplemento] library module.

Here are the Italian words, implemented as synonyms:

|   ALL   |  AND  |    BUT    | THEM |  NOISE  |
|---------|-------|-----------|------|---------|
| `tutto` | `e`   | `tranne`  |      | `il`    |
| `tutti` | `poi` | `eccetto` |      | `lo`    |
| `tutte` |       | `escluso` |      | `la`    |
|         |       | `esclusa` |      | `i`     |
|         |       | `esclusi` |      | `gli`   |
|         |       | `escluse` |      | `le`    |
|         |       |           |      | `'l'''` |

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



<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!-- Alan ITA Links ---------------------------------------------------------->

[lib_supplemento]: https://github.com/tajmone/Alan3-Italian/blob/master/alanlib_ita/lib_supplemento.i "View the source file"


<!-- Pivotal ----------------------------------------------------------------->


<!-- Pivotal #3991234 » Language texts in external files  -->

[Pivotal #3991234]: https://www.pivotaltracker.com/n/projects/92303/stories/3991234 "View it on Pivotal Tracker"

<!-- Pivotal #3991235 »  How to handle special dictionary entries in unsupported languages? -->

[Pivotal #3991235]: https://www.pivotaltracker.com/n/projects/92303/stories/3991235 "View it on Pivotal Tracker"
