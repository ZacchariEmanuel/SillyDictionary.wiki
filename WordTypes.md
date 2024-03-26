WordTypes are properties that are assigned to words. They determine if a word is eligible to replace a token. 

***

Some WordTypes have special rules that are applied to them:

### -ing

The word is also considered to be a present tense Verb if "ing" is added to the end.
i.e. `Speak | Verb, -ing` produces the same result as the lines `Speak | Verb` and `Speaking | Verbing` together

### -ed

The word is also considered to be a past tense Verb if "ed" is added to the end.
i.e. `Kick | Verb, -ed` produces the same result as the lines `Kick | Verb` and `Kicked | Verbed` together

***

Other WordTypes have special rules applied to them when a sentence is choosing a token to replace them with:

### SuperNoun

A super noun generates a noun with probabilities to alter that noun. For example, a `SuperNoun` may be replaced by
* A title followed by a name: "Mr.Johnston"
* A Noun preceded by an adjective: "Long Camera"
* A SuperNoun transformed through the SuperNoun transformation: "Mr.Long Camera"
* A title, noun, random letter, name, adjective and noun in sequence with formatting: "Mrs.Brick P. Johnston's terrible pig"
* And more...!

### Noun

A Noun may pick from Noun WordTypes, but may also pick from words with WordTypes considered to be nouns i.e. a Job "Salesman", an Agentive "Lover" etc.

### Number

A Number may select a WordType tagged with Number or a random number from 1 to 1000. WordType numbers are chosen more often than randomly generated numbers.

