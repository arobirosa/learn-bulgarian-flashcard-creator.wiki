# Why pronouns can't be imported?

Because the way they are stored in the database with flashcards is completely different from the way they are stored on the grammatical database.

For example, if you try to import these demonstrative pronouns with this file:
~~~
тоя=this (male), short form
оня=that (male), short form
тая=this (female), short form
оная=that (female), short form
туй=this (neutral), short form
онуй=that (neutral), short form
туй=this (neutral), short form
онуй=that (neutral), short form
тия=this (plural), short form
ония=that (plural), short form
~~~
You will get the error: "ERROR: The following word wasn't found" because the flashcard creator must store all 8 words like 2 rows on the table adjectives. And it is unclear form the derivative forms table, how to build this row.

All common pronouns should be already in the flashcard database because they are learned in levels A1 and A2. If you find anyone missing, just create a task issue and I will add them.

# Why common surnames and names can't be imported?

I decided not to study Bulgarian surnames and names using flashcards but remembering people. I prefer to use flashcards, please create a new feature issue.

# Why ordinals and numerals can't be imported?

The ordinals and numerals up to 10 should be already in the flashcard database because they are learned in levels A1 and A2. If you find anyone missing, just create a task issue and I will add them.
