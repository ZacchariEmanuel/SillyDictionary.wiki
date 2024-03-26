Sentences are the base component that get filled in with words from a word bank text file to generate new sentences.

When sentences are generated, they are randomly pulled from a Sentence bank text file. Each line in the file is parsed as a new sentence. Sentences are constructed from normal text and `Tokens`. `Tokens` are the spots in sentences that are replaced by words from the Word bank. For example, the sentence `I went to the {Place} to get a {Noun}` might generate the sentence: `I went to the Hospital to get a Hotdog`

A token is identified by two curly braces `{}` with information about what should replace the token in between. 

* You can place a WordType between the spaces to have the code pick a random word from that WordType.

e.g. `I am a huge {Noun}` may become `I am a huge Chicken`

* You can have the token pick from multiple WordTypes by using a comma to separate the values

e.g. `My name is Mr.{Noun,Name}` may become `My name is Mr.Brick` or `My name is Mr.John`

* You can have a token pick from WordTypes or predetermined text by surrounding the text with quotation marks

e.g. `My name is Mr.{Noun,"Clean",Name,"T"}` may become `My name is Mr.Cup`, `My name is Mr.Clean`, `My name is Mr.Emily`, or `My name is Mr.T`

* You can have a token pick from options with different probabilities by writing a number or the word `default` followed by `%` followed by the option

e.g. `My name is Mr.{10%Noun,30%"Clean",Name,default%"T",Verb}` Will pick a `Noun` 10% of the time, `Clean` 30% of the time, `T` a default percentage determined by the code, and will divide the remaining probability between `Name` and `Verb`

* You can use the word `Blank` to have the token replaced with nothing

e.g. `I see a {40%"HUGE",Blank} cow` will say `I see a HUGE cow` 40% of the time and `I see a cow` the rest of the time (60%)

* If you change the case of the WordType to specify the case you would like to output

e.g. `{Noun}` will produce `Cow`, `{NOUN}` will produce `COW`, and `{noun}` will produce `cow`

There are special WordTypes that produce results different than simply replacing the token with a word that has that WordType. You can find those special WordTypes <here>