# Why pronouns and numerals can't be imported?

Because the way they are stored in the database with flashcards is completely different from the way they are stored on the grammatical database.

For example, if you try to import these demonstrative pronouns with this file:
~~~
тоя=this (male), short form=expression
оня=that (male), short form=expression
тая=this (female), short form=expression
оная=that (female), short form=expression
туй=this (neutral), short form=expression
онуй=that (neutral), short form=expression
туй=this (neutral), short form=expression
онуй=that (neutral), short form=expression
тия=this (plural), short form=expression
ония=that (plural), short form=expression
~~~
You will get the error: "ERROR: The following word wasn't found" because the flashcard creator must store all 8 words like 2 rows on the table adjetives. 

All the pronouns should be already in the flashcard database because they are learned in levels A1 and A2. If you find anyone missing, just create a task issue and I will add them.

# Why common surnames and names can't be imported?

I decided not to study Bulgarian surnames and names using flashcards but remembering people. I prefer to use flashcards, please create a new feature issue.