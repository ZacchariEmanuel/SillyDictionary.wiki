Words are the components that get filled into the sentences you supply to be generated.

Words are pulled from a Word bank text file. Each line in the file is parsed as a new word. Words take the form of:
 `Word | WordType1, WordType2, WordType3 ... WordTypeN`

For example, the word Fly is a Noun and a Verb so it would be written on a new line in the file as:
`Fly | Noun, Verb`

A word can have any number of WordTypes.

Some WordTypes have special rules in the code that allow them to be interacted with differently. For example, a word with the word type `-ed` means it can be used as both a `Verb` and a past tense verb "`Verbed`" so long as "ed" is added to the end of the word.