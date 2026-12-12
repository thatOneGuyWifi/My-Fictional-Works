# Introduction

What is Magvo-Stellarean? Magvo-Stellarean is a conlang made by me for my fictional universe/series, **"Empires in Space" (EiS)**. EiS is basically a collection of stories (and lore) which happens inside the EiS universe/multiverse; it's similar to something like the Marvel Cinematic Universe (MCU) but a better comparison would be history, Empires in Space is sci-fi alt history.

Magvo-Stellarean is designed to be a logical language. Magvo-Stellarean uses it's own alphabet called the **"Magvo-Stellarean Marked Alphabet"**. A marked alphabet is similar to an abugida but it has more articulation diacritics than just vowels.

Here is the Magvo-Stellarean Marked Alphabet:

<img src="images/Magvo-Stellarean/Magvo-Stellarean%20Marked%20Alphabet.png">

However, the Magvo-Stellarean Marked Alphabet (as of yet) is not included in unicode so we cannot write it in plain text. Due to this: Magvo-Stellarean is written in it's own custom latin script, called the **"Romanized Magvo-Stellarean Script" (RMSS)**.

# Romanized Magvo-Stellarean Script (RMSS)

## Vowels

a: /a/  
ā: /æ/  
e: /e/  
i: /i/  
ī: /ɪ/  
ō: /ɔ/  
o: /o/  
ū: /ɤ/  
u: /u/  

*(The order goes from Front-Open to Back-Close.)*

## Consonants

### Plosives

p: /p/  
b: /b/  
t: /t/  
d: /d/  
k: /k/  
g: /g/

### Nasals

m: /m/  
n: /n/  
ŋ: /ŋ/

### Fricatives

f: /f/  
v: /v/  
s: /s/  
z: /z/  
x: /x/  
q: /ɣ/  
h: /h/

### Approximants

w: /w/  
r: /ɹ/  
y: /j/  
l: /l/  

### Affricates 

c: /tʃ/  
j: /dʒ/

### Reverse Digraph (1 letter = 2 consonants)

θ: /tɹ/
ð: /dɹ/

### Diacritics

eʰ: aspirates a consonants.  
e̪: makes the phoneme have a dental articulation.  
e̹: makes the phoneme have a retroflex articulation.

*(The e is just an example sound, also you can only apply these diacritics to consonants.)*

# Phonology

The phonology of Magvo-Stellarean is very expressive; there isn't much phonology in Magvo-Stellarean. Magvo-Stellarean mostly leaves it phonological works to any dialects of Magvo-Stellarean. Magvo-Stellarean presented here is referred to as Base Magvo-Stellarean when talking about dialects of Magvo-Stellarean. However—even with Base Magvo-Stellarean's loose phonology—it still has some phonology. We will get into that right now.

**Syllable Structure**: (C)(C)(C)(C)V(C)(C)(C)(C)

The C here means consonants and the V here means vowel. The C's are also inside parenthesis which indicates that the consonants are not required for a syllable (while a vowel is).

The first 4 pairs of C's are called the onset, the V is called the nucleus and the second 4 pairs of C's are called the coda. In the onset and coda: all consonants (in Magvo-Stellarean) are accepted, in the nucleus: all sonorants are accepted; which includes vowels (monophthongs, diphthongs, triphthongs) and sonorant consonants.

You might be asking, "wait... Consonants can be inside a nucleus?" And yes, a *sonorant* consonant can be the nucleus of a syllable; but only sonorant consonants (n, n̹, n̪, m, ŋ, w, r, r̹, y, l, l̹, l̪), not any other consonants.

Usually, the first syllable in Magvo-Stellarean is stressed

Magvo-Stellarean does not have long sonorants, all of their sonorants are short.

Base Magvo-Stellarean also has 2 phonotactic constraint, they are:

*Constraint #1*: an aspirated phoneme cannot be at the end of a syllable; for example: a word like /kīkʰ/ is not permitted. An aspirated phoneme can be at the start or in the middle of a syllable but not at the end.

*Constraint #2*: Two consonants whose only difference is voicing cannot appear in adjacent within a syllable; for example: /pb/ or /bp/ is not permitted but /pk/ and /kp/ are. A word like /ekgi/ (two consonants who only differ in voicing are put in adjacent; kg) is permitted as long /ek/ and /gi/ are within different syllables.

Magvo-Stellarean also typically doesn't have sound lengthening.

# Syntax

*Word Order*: Subject-Verb-Object (SVO). What this means means is that the subject comes first, then verb and finally the object. English also follows the same word order aswell. A sentence like "Manin eats ice-cream" is allowed but "Manin ice-cream eat" or "Eat Manin ice-cream" or any other order is *not*. Magvo-Stellarean's syntax has strict order placement and breaking them can either change the meaning (the man eats the cake vs the cake eats the man) or make the sentence ungrammatical (eat the man the cake).

Along with word order, Magvo-Stellarean has a strict phrase structure rule. A phrase structure rule means how words inside phrases/sentences should be arranged to be grammatical. Magvo-Stellarean's phrase structure rule is:

S →  (CP) NP (Mod) \[Conj Mod]* VP \[Conj S]* (Q)  
NP →  N' \[Conj N']* PP* (CP)  
N' →  (D) N (AdjP) \[Conj AdjP]* PP*  
AdjP →  Adj (DegAdv)  
VP →  V' \[Conj V']* PP* (CP)  
V' →  (Neg) V (AdvP) \[Conj AdvP]* (AdjP) \[Conj AdjP]* (NP)² \[Conj NP]* PP*  
AdvP →  Adv (DegAdv)  
PP →  P {VP, NP, Q}  
CP →  C S

Let's go over what this means. S means "Sentence" and the arrow states the rules of how a sentence should be structured. Let's first look at CP. CP means "Complimentizer Phrase"; a complimentizer links a clause to another one and also marks the type of a clause (like: that, if, whether, etc). A Complimentizer Phrase (here) means: the sentence (clause) is preceded by the complimentizer to put in the sentence (as you can see above at the end, C means the complimentizer). The sentence-level CP must be placed first as by the rule. Note that all subordinating conjunctions in Magvo-Stellarean are complimentizers.
 
Now NP. NP means "Noun Phrase"; it means a phrase that is headed/determined by a noun but think of it as a noun with all of it's modifiers. N' (N-bar) points to the noun with it's closer modifiers; while the NP has looser modifiers. The \[Conj N']* means after the first noun: there can be zero or more nouns—with it's closer modifiers—connected by a conjunction (like: and, or, etc). PP means "Prepositional Phrase"; we will get to them later. The asterisk (*) means there can be zero or more PP. The (CP) means there can optionally be a CP inside the NP (used for relative clauses). Note that anything inside parenthesis are optional.

Now N'. The (D) means there can optionally be a determiner before the noun (N means noun); a determiner specifies (determines) the noun; for example: the noun "dog" on it's own is ambiguous but the determiner "my" before dog ("my dog") specifies that among all the dogs out there, my dog is being talked about. AdjP means "Adjective Phrase"; it means a phrase headed by an adjective but think of it as a adjective with it's degree adverb; degree adverb means how "intense" the adjective is.

Going back to S, Mod. Mod means modal; a modal is a clause-level marker that expresses the speaker's attitude about the clause (necessity, possibility, obligation, permission, ability); you should know about them if you learned auxiliary verbs. \[Conj Mod]* means the same thing as \[Conj N']* but replace noun with modals. Note that \[Conj X]* means anything inside X can be zero or more combined with conjunctions.

Now VP. VP means "Verb Phrase"; it means a phrase headed by a verb but think of it as the verb with all of it's modifiers and the object. If you are wondering why the object is inside the VP and not in it's own NP outside the VP, it's because: the subject and object is called the **"Predicate"** and the verb effects the object. The optional CP here is for CP chosen by the verb (like: "I know *that* he left", "I wonder *whether* the show ended").

Now V' (V-bar). V-bar points to verbs with it's closer modifiers. Neg just means a negation particle/word that negates the verb. Magvo-Stellarean only has *one* negation particle (nīr). "AdvP" means "Adverb Phrase"; it means a phrase headed by an adverb but think of it as an adverb with it's degree. You might be wondering why an AdjP* is followed right after, don't adjectives modify nouns? The adjective here is a **"Predicate Adjective"**; an adjective inside the predicate/followed by a verb; for example: in the sentence "I feel happy": happy is the predicate adjective. The (NP)² and \[Conj NP]\* is the object; (NP)² accounts for both direct and indirect objects.

Now PP. PP means a phrase headed by a preposition but think of it as a preposition with it's NP or VP. {VP, NP, Q} means there can either be an VP, NP or Q (Question particle, see further). You might be wondering why there is PP inside both NP, N', VP and V'. This is because prepositions closer to the noun/verb are put inside the PP inside N'/V' and looser prepositions are put inside the PP inside NP/VP.

Going back to S, \[Conj S]* means sentences can be linked together by a coordinate conjunction.

Now Q. Q means a question particle (in Magvo-Stellarean), it turns the sentence into a question and also asks the type/content (asking for a type of information).

That is the standard PS (phase structure) rule for Magvo-Stellarean. However, there is exceptions to this, let's look at them:

**Q-particle Sentence**:

S →  Q

Q-particle sentences makes the question particle the entire sentence, only taking a question particle.

**Impersonal Sentence**:

S →  NP

Impersonal sentences mean there is no subject/not referring to a subject; usually says an event is happening/has happened/will happen (like: "it's raining"/"it rained"/"it will rain). The NP here is the event.

---

Magvo-Stellarean also follows a strict order on preposition order, adjective order and adverb order. The order of prepositions are:

Agent > Means > Instrument > Reason > Comitative > Comparative > Directional > Place > Time

Let's go what each means.

*Agent* comes first; agent means who is the doer of action/experiencer of an experience/creator of a creation; for example: "The cake was eaten *by* the man", "love is felt *by* Maria", "Judas *by* Lady Gaga".

*Means* come next; means mean the method of the action/how it was done; for example: "She made the food *by* cooking", "He went to the store *by* car". 

*Instrument* means by what tools was the action done; for example: "He cut the carrots *with* a knife", "He framed the picture *with* nails and hammer".

*Reason* means the reason for the action; for example: "Matthew went to the cafe *to* relax", "Jessica does her job *for* money".

*Comitative* means who the action was done with; for example: "Mark joined the army *with* Roger", "Daniel climbed the stairs *with* Emilia".

*Comparative* means comparison; by what the noun is being compared to; for example: "Drew is taller *than* Mike", "Andrew runs fast *like* a cheetah."

*Directional* means direction; where the noun is going/comes from; for example: "Jenna walks *to* the store", "Henry is *from* London", "The coffee fell *off* the table", "He climbs *up* the mountain."

*Place* means in what place the action occurred/will occur/where the noun is; for example: "She threw up *on* the sink", "Meet me *at* my house", "The cat is *in* the box".

*Time* means when the action occurred/will occur; for example: "The dinner was finished *by* night", "David was told to met Alex *at* 6 PM."

---

The order of adjectives are:

Age > Material > Origin > Shape > Size > State > Color > Opinion

*Age* means how young/old is the noun; for example: "the *young* maiden", "the *old* man", "the *middle-aged* worker".

*Material* means what material the noun is made of; for example: "The *clay* tablet", "The *rocky* surface", "The *iron* armor".

*Origin* means the origin of the noun; for example: "The *French* food", "The *Chinese* outfit", "The *Russian* land".

*Shape* means the shape of the noun; for example: "The *square* tablet", "The *round* earth", "The *rectangular* box".

*Size* means the size of the noun; for example: "The *small* dog", "The *big* house", "The *tall* rabbit".

*State* means the state of the noun; for example: "The *burning* city", "The *broken* vase", "The *hollow* hole".

*Color* means the color of the noun; for example: "The *blue* sky", "The *yellow* star", "The *green* grass".

*Opinion* means the opinion the speaker has about the noun; for example: "The *bad* wolf", "The *great* king", "The *horrible* outcome".

---

The order of adverbs:

Manner > Place > Time > Frequency > Subject-Oriented > Modal > Pragmatic > Opinion > Degree

*Manner* means in what way the action was done; for example: "He ran *quickly*", "She sleeps *peacefully*", "John ate *steadily*".

*Place* means where the action happened; for example: "John ran *outside*", "She lives *here*", "Emily works *there*".

*Time* means when the action happened/will happen; for example: "The work was done *yesterday*", "The homework will arrive *soon*", "The message will be received *tomorrow*."

*Frequency* means how often the action is done; for example: "Drake eats *often*", "Harry studies *rarely*", "He draws *sometime*."

*Subject-Oriented* means the mental state, intention and disposition of the subject; for example: "She ate *reluctantly*", "He helps *kindly*", "Sarah laughed *accidentally*".

*Modal* means the speaker's degree of certainty about the action; for example: "They forgot *probably*", "Jake left *obviously*", "Paul lied *apparently*"

*Pragmatic* means how the speaker frames their own utterance; for example: "I forgot, *honestly*", "We need to talk, *seriously*", "I apologize, *sincerely*".

*Opinion* means the speaker's opinion about the action; for example: "Daniel was saved, *fortunately*", "The vase broke, *sadly*", "She agreed, *surprisingly*".

*Degree* shows intensity in a verb/adjective/adverb; for example: "he runs *very* quickly", "she likes him *very* much".

# Affix Order (Morphotactics)

The way affixes are ordered is by *scope*. That alone sounds a bit vague and it is, so let me explain further. Derivational morphemes come first and inflectional morphemes come next.

But saying derivational morphemes come first then inflectional morphemes is still a bit vague. So to figure out scope: look if the affix is modifying the root word, the affixed root word, the affixed affixed root word and so on, the affix the modify the root words come first, then the affix that modify the affixed root and so on. Think of it as: affixes which modifies the core word comes first and the affixes which modify the modified words come next and so on.

Also, the same thing applies to free morphemes combining into one word aswell.

*(Quick Note: I also wanted to put what will constitute as a prefix or suffix since Magvo-Stellarean uses both but I decided I'll figure it out as I go and give the reason why.)*

# Grammatical Morphemes

Grammatical morphemes are words that convey a grammatical meaning (alongside a semantic one). They are a closed-class category; i.e: they are built into the language and *typically* does not accept new additions (unlike nouns and verbs).

Functional morphemes are grammatical morphemes that can stand on their own. Morphemes that can stand on their own are called **"Free Morphemes"**. Inflectional morphemes are grammatical morphemes that *cannot* stand on their own; they need a word. Morphemes that need a word are called **"Bound Morpheme"** (affixes).

## Functional Morphemes

### Complimentizers

1. Ø: Declarative ("that"). You might be confused by "Ø" as this is not an letter in the RMSS or Magvo-Stellarean's marked alphabet. Ø (it's name "null") means that, in the C slot: you do not put anything there *and* you do not pronounce it (there is no pronunciation for it in Magvo-Stellarean anyways). This is called juxtaposing (here).  
2. pir: "pir" is a complimentizer that expresses uncertainty; similar to how "whether"/"if" expresses uncertainty in some sentences in english.  
3. dūko: "dūko" is a complimentizer that expresses a command/order given by the speaker.  
4. ōsb: "ōsb" is a complimentizer that expresses purpose; similar to "to"/"so that"/"in order to" in english.  
5. sib: "sib" is a complimentizer that expresses concession ("despiteness" if you can call it); similar to "although" in english.  
6. bis: "bis" works similarly to "sib" with the difference being "sib" expresses a factual concession and "bis" expresses a hypothetical concession; similar to "even if" in english.  
7. sūlūs: "sūlūs" is a complimentizer that expresses a clause happened/is happening/will happen at a point in time; similar to "when" and "while" in english. When and while are the same word in Magvo-Stellarean as tense affixes tells when it's happening.  
8. xīn: "xīn" is a complimentizer that expresses the matrix (main) clause happened after the compliment clause; similar to "after" in english.  
9. nīx: "nīx" works similar to xīn with the only difference being the matrix clause happens *before* the compliment clause; similar to "before" in english.  
10. kʰerpi: "kʰerpi" is a complimentizer that expresses that the matrix clause will happen/will not happen until the compliment clause is fulfilled; similar to "until"/"unless" in english.
11. qōv: "qōv" is a complimentizer that expresses a comparison difference between the clauses; similar to "than" in english.  
12. vōq: "vōq" is a complimentizer that expresses a comparison similarity between the clauses: similar to "as" in english.  
13. cuz: "cuz" is a complimentizer that expresses reason/cause; similar to "because" in english.  
14. t̪ʰīf: "t̪ʰīf" is a complimentizer that expresses a condition; similar to "if" in english. T̪ʰīf and sūlūs is similar because they both can express condition but t̪ʰīf emphasizes that the condition is hypothetical while sūlūs emphasizes that the condition will more likely happen.

Most question particle (excluding: vyīn and vanat̪. See [Question Particle](#question-particles)) are also complimentizers; often paired with the verb "know".

### Determiners

1. pāxo: "pāxo" is a determiner that expresses the noun is close to the speaker; similar to "this" in english.
2. vōnj: "vōnj" is a determiner that expresses the noun is far *but* not to far—mid range—from the speaker.
3. mīūn: "mīūn" is a determiner that expresses the noun is far from the speaker; similar to "that" in english (like: "that dog").
4. ūn: "ūn" is a determiner that refers to a noun that has been previously mentioned (aforementioned); similar to "that" in english (like: "that (aforementioned) man". That does a lot of things in english).
5. kom: "kom" is a determiner that selects all instances inside a (noun) category; similar to "all" in english.
6. t̹um: "t̹um" is a determiner that selects most (not all) instances inside a (noun) category; similar to "most" in english.
7. mut̹: "mut̹" works similar to t̹um with the difference being it selects a few instances inside a (noun) category; similar to "few" in english.
8. jat: "jat" is a determiner that selects many (but not most or all) instances inside a (noun) category; similar to "many" in english.
9. taj: "taj" works similar to jat with the difference being it selects a few instances inside a (noun) category. Taj is different from mut̹ as mut̹ only selects a minority while taj selects a bigger minority; still being smaller than jat, and jat is smaller than t̹um.
10. kit̪: "kit̪" is a determiner that selects any number of instances inside a (noun) category; that could be most, many or few. It's used to express that the speaker is uncertain about the volume. It is similar to "some" in english.
11. esīsta (es + -īsta): 1st person singular possessor ("my"/"mine" in english. See [Case](#case) and [Pronouns](#pronouns) for 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21).
12. darīsta (dar + -īsta): 2nd person singular possessor ("your"/"yours" in english).
13. t̪ʰed̪aīsta (t̪ʰed̪a + -īsta): 3rd person singular possessor ("his"/hers" in english)
14. esdarsaīsta (esdarsa + -īsta): inclusive 1st person dual plural possessor (inclusive "our both" in english).
15. esdariymīsta (esdariym + -īsta): inclusive 1st person plural possessor (inclusive "our" in english).
16. essaīsta (essa + -īsta): exclusive 1st person dual plural possessor (exclusive "our both" in english).
17. esiymīsta (esiym + -īsta): exclusive 1st person plural possessor (exclusive "our" in english).
18. darsaīsta (darsa + -īsta): 2nd person dual plural possessor ("your both" in english).
19. dariymīsta (dariym + -īsta): 2nd person plural possessor ("your all" in english).
20. t̪ʰed̪asaīsta (t̪ʰed̪asa + -īsta): 3rd person dual plural possessor ("their both" in english).
21. t̪ʰed̪aiymīsta (t̪ʰed̪aiym + -īsta): 3rd person plural possessor ("their"/"theirs" in english).

All numbers can also be determiner; like in the example "three dogs": three is a determiner.

### Conjunctions (Coordinate)

1. ent: "ent" is a conjunction that connects words, phrases or even clauses together of equal importance; similar to "and" in english.
2. zōc: "zōc" is a conjunction that list alternatives where one, all or any sequence can be possible; similar to the inclusive "or" in english.
3. cōz: "cōz" works similar to zōc with the difference being cōz is exclusive instead if inclusive; that means only *one* element (word, phrase, clause) can be possible.
4. deŋ: "deŋ" is a conjunction that contrasts the preceding element (word, phrase, clause); similar to "but" in english.
5. jep: "jep" is a conjunction which introduces an clause and states that clause happened after the previous one in a sequential order.

### Preposition

1. ðaf: agent preposition ("by" in english).
2. vīs̹: means preposition ("by" in english, they are different).
3. wūz: instrument preposition ("with" in english).
4. wenpʰri: reason preposition ("to"/"for" in english).
5. īzc: comitative preposition ("with" in english, they are different).
6. virto: difference comparative preposition ("than" in english).
7. oθiv: same comparative preposition ("as" in english).
8. yaāj: goal directional preposition ("to" in english).
9. hīz̹: source directional preposition ("from" in english).
10. eqil: in-and-out directional preposition ("through" in english).
11. nior: side-to-side directional preposition ("across" in english).
12. bāken: parallel directional preposition ("along" in english).
13. wāxo: above directional/place preposition ("over" in english).
14. fav: below directional/place preposition ("under" in english).
15. t̪ism: by-and-beyond directional preposition ("past" in english like "he walked past her").
16. kyr: circular directional/place preposition ("around" in english).
17. hōns: up vertical directional preposition ("up" in english).
18. psr: down vertical directional preposition ("down" in english).
19. rīvs: left horizontal directional/place preposition ("left"/"left of" in english).
20. yanto: right horizontal directional/place preposition ("right"/"right of" in english).
21. ŋus: front depth directional/place preposition ("front"/"front of" in english).
22. svir: behind depth directional/place preposition ("behind"/"behind of" in english).
23. āj: point place preposition ("at" in english).
24. ŋōl: enclosed place preposition ("in" in english).
25. wek: surface place preposition ("on" in english).
26. īvs: near place preposition ("near" in english).
27. cʰog: mid-range place preposition.
28. udsa: far place preposition ("far from" in english).
29. podom: between place preposition ("between" in english).
30. jax: beyond place preposition ("beyond" in english).
31. vyic: time preposition ("at" in english, they are different).

### Modal Verbs

1. gōs̹p: obligatory/necessity modal ("must" in english).
2. veb: weaker obligatory/necessity modal ("should" in english)
3. kīūg: possibility modal ("may" in english).
4. koag: possibility modal with lower confidence.
5. kiug: possibility modal with higher confidence.
6. qāŋ: ability modal ("can" in english).
7. eiθig: obligation-not-required modal ("don't have to" in english).
8. zobe: sight evidentiality modal (the speaker saw).
9. zacīs: audible evidentiality modal (the speaker heard).
10. zoap: feeling evidentiality modal (the speaker felt).
11. uyls: inferred evidentiality modal (the speaker inferred from evidence).
12. kūlk: reported/hearsay evidentiality modal (the speaker heard from another source).
13. rāf: assumptive evidentiality modal (the speaker assumes).
14. hej: hypothetical modal ("would"/"would have" in english).

### Pronouns

Note that Magvo-Stellarean does not give nominative and accusative case unlike english.

1. es: 1st person singular pronoun ("I"/"me" in english).
2. dar: 2nd person singular pronoun ("you" in english).
3. t̪ʰed̪a: 3rd person singular pronoun ("he"/"she"/"it", Magvo-Stellarean doesn't distinguish it by gender).
4. esdarsa (es + dar + -sa): inclusive 1st personal dual plural; it includes both the speaker and listen, *no one else* (inclusive "we" in english but it takes two people. See [Plurality Marking](#plurality-marking) for 4, 5, 6, 7, 8, 9, 10, 11).
5. esdariym (es + dar + -iym): inclusive 1st person plural; it includes the speaker, the listener and other people (inclusive "we" in english).
6. essa (es + -sa): exclusive 1st person dual plural; it includes the speaker and someone else *but* not the listener (exclusive "we" in english but it takes two people)
7. esiym (es + -iym): exclusive 1st person plural; it includes the speaker, other people *but* not the listener (exclusive "we" in english).
8. darsa (dar + -sa): 2nd personal dual plural; it includes the listener and another person that isn't the speaker ("you both" in english).
9. dariym (dar + -iym): 2nd person plural; it includes the listener, other people *but* not the speaker ("you all" in english).
10. t̪ʰed̪asa (t̪ʰed̪a + -sa): 3rd person dual plural; it includes two people not in the conversation ("they both" in english).
11. t̪ʰed̪aiym (t̪ʰed̪a + -iym): 3rd person plural; it includes 3 or more people not in the conversation ("they" in english).

### Focus Particles

Syntactically: focus particles are adverbs/adjectives but semantically have a different use than to regular adverbs/adjectives. Focus particles focuses on a constituent (a part of a sentence) of a sentence and tells something about the alternative to the focus relative to the background. It basically focuses on a part of a sentence and tells something about the other options of the focused part.

1. d̪i: "d̪i" is a focus particle that eliminates all the other alternatives ("only" in english).
2. yio: "yio" is a focus particle that says the focused constituent is least likely to do the action stated in the background and the action is still done ("even" in english).
3. n̹ō: "n̹ō" is a focus particle that says the focused constituent noticeably done/does the action stated in the background ("especially" in english).

### Negation

As stated previously, Magvo-Stellarean only has *one* negation particle which is "nīr".

### Question Particles

1. vyīn: "vyīn" is a question particle where the speaker expects a yes or no answer.
2. vāmo: "vāmo" is a question particle that asks the identification of a person ("who" in english).
3. vāko: "vāko" is a question particle that asks the identification of a non-person/thing (object, event, content, etc. "what" in english).
4. vūst: "vūst" is a question particle that asks the method of an action ("how" in english).
5. vid: "vid" is a question particle that asks the manner of an action ("how" in english, they are different).
6. vōl: "vōl" is a question particle that asks the place of an action ("where" in english).
7. vīb: "vīb" is a question particle that asks the time of an action ("when" in english).
8. vunu: "vunu" is a question particle that asks the reason of an action ("why" in english).
9. vanat̪: "vanat̪" is a question particle that signals the speaker is confused and wants clarification ("what" in english, they are different).
10. vista: "vista" is a question particle that asks who/what owns the thing/entity stated ("whose" in english).
11. vlos: "vlos" is a question particle that asks with who/what the action was done ("with who" in english).
12. vkaf: "vkaf" is a question particle that asks with what (instrument) the action was done ("with what" in english).

## Inflectional Morphemes

### Tense

All tenses are prefixes because I feel like that when something happens should come first.

1. īr-: marks the future.
2. īd-: marks the past.

### Plurality Marking

All plural markings are suffixes because I feel like that the number of something should come after.

1. -sa: marks that the noun is exactly two; not more or less. -sa can also be used with verbs to emphasize that the verb happened *twice* but is usually not added.
2. -iym: marks that the noun is 3 or more. -iym is also used on verbs to mark imperfective habitual.
3. -un: -un is used with verbs to emphasize that a verb happened *once* but is usually not added. -un is not used for nouns.

### Case

All case markings are suffixes as I feel like where a noun belongs should come after.

1. -īsta: genitive marking; makes the noun a possessor of another noun; similar to "'s" in english.
2. -eo: dative marking; marks the indirect object/recipient.

### Preposition Disambiguation

Prepositional disambiguation inflections disambiguates adnominal preposition (the preposition belongs to the object) and adverbial preposition (the preposition belongs to the verb).

1. -ce: adnominal preposition
2. -aī: adverbial preposition

### Reflexive Marker

A reflexive marker marks a pronoun. The marker points back to the subject pronoun, referring back to itself; it's basically "-self" in english. Magvo-Stellarean has one reflexive marker (like english), which is: *"hof-"*.

# Aspect

Aspect is always marked with tenses (and plurality with habitual).

- Perfective & Perfect (Magvo-Stellarean doesn't separate them): īd-\[verb].
- Imperfective Progressive: <īd if past, īr if future; nothing if present>-\[subject] \[verb].
- Imperfective Habitual: <īd if past; nothing if present>-\[verb]-iym

# Numbers

Magvo-Stellarean has it's own number writing system but we will use the arabic numbers (1, 2, 3...) we all know with using RMSS.

<img src="images/Magvo-Stellarean/Magvo-Stellarean%20numbers.jpg">
(Magvo-Stellarean numbers)

The image shows the name of the said numbers but I'll still list them here:

- dax: zero
- un: one.
- sa: two.
- opes: three.
- nac: four.
- wifen: five.
- ātqaz: six.
- yejōs: seven.
- fūhīr: eight.
- māval: nine

For numbers greater than nine: Magvo-Stellarean uses scientific notation to count their numbers, that is: $n\times 10^m+x$. The suffix "-uzi" indicates the number is being multiplied by ten; so to say 10 in Magvo-Stellarean, you say: "unuzi"; to say 12, you say: "unuzi sa"; to say 58, you say: "wifenuzi fūhīr". Remember the format being: n + -uzi (+ x).

When m>1 ($10^2$, $10^3$ etc), you use: ī- + m at the end of uzi; in other words: use ī- + \[number of m] at the end of uzi. "ī-" turns the number (m) into a suffix that attaches to the suffix uzi, "ī-" indicates that the number is raised to a power. To say 100 in Magvo-Stellarean, you say: "unuziīsa"; to say 2,011, you say: "sauziīopes unuzi un". Remember the format being: n + -uzi + ī- + m (+ x)

A problem arrives when we wanna say something like $2\times 10^{12}$ (2 trillion), with our current understanding, we would write it as: "sauziīunuzisa". In text, there is no ambiguity since there is no space but in speech: it can either be 2 trillion or 20 billion and 2 (sauziīunuzi sa). So to disambiguate the 2 trillion from 20 billion and 2: we use "e-", which indicates it belongs to the powered number (and also turns it to a suffix). So to actually say 2 trillion in Magvo-Stellarean, you say: "sauziīunuziesa". To say $2\times 10^{22}$, you say: "sauziīsauziesa". The pattern follows for m=100+. Remember the format being: n + -uzi + ī- + y (y being the first number of m) + e- + z (z being the second number of m) (+ x)

The prefix "s̪i-" makes the number an ordinal number (1st, 2nd, 3rd, 4th, 5th, etc). So, "s̪iun" means 1st, "s̪isa" means 2nd, "s̪iopes" means 3rd, "s̪inac" means 4th, "s̪iwifen" means 5th, "s̪iunuziīsa" means 100th and so on. You write ordinals in number (1st, 2nd, 3rd, not first, second, third) by: s̪i- + \[number]. So s̪i1 is 1st, s̪i2 is 2nd, s̪i3 is 3rd and so on.

# Root Words

Root words (root morpheme) is the core meaning of a word with affixes; in the word "unhappiness": "happy" is the core meaning while the affixes "un-" and "-ness" attach to the word to modify it.

In Magvo-Stellarean root words are almost always free morphemes (other languages can have bound root morphemes; like "ceive" with "receive" and "perceive" in english) with the exception of place names.

This section will show the root words of Magvo-Stellarean.

## Verbs

Before going into the list of verbs, each verb has a subcategory which tells if a verb is transitive, intransitive, ditransitive or takes other arguments. The notation for that is written as: V (__ XP) where V is the verb, __ is where the verb is placed and XP are any additional/required arguments. Also note that verbs with (__ NP) also means (__ AdvP)/(__ PP) until stated otherwise and (__ NP) verbs can drop the NP if there is a modal before it, if it's habitual or if it refers back to the subject. 

1. fās: eat/drink/consume (__ NP)
2. tʰapos: asleep (__)
3. θība: trying to sleep but not yet fallen asleep (__)
4. fimi: exist; sometimes used in the modal slot as the copula "to be" for emphasis. Also used as a copula verb in the V slot when there is no apparent verb; like "Charlie *is* red" (__)
5. āko: act, as in committing an action (__ NP)
6. yahūl: live, as in to be alive (__)
7. yamīr: die (__)
8. leŋf: live, as in to live in a place (__ PP). (__ AdvP) and (__ PP) do not apply here.
9. vīg: to feel something about someone, with the prefix "pye-": it turns to "pyevīg"—which means like—and with the prefix "ban-" it turns to "banvīg"; which means dislike. Vīg on it's own means having a neutral feeling for someone (__ NP)
10. dujes: move with your legs; walk (__)
11. fake: speak/say (__ NP/CP)
12. ōnðov: write (__ NP/CP)
13. savart: teach/explain (__ NP/CP)
14. kemat̪: learn/study (__ NP/CP)
15. vik: feel (in general) (__ NP/AdjP/CP)
16. hōt̹a: give/sell/lend (__ $\text{NP}_ {\text{direct}}$ $\text{NP}_ {\text{recipient}}$)
17. xonon: have/possess/get/take/buy/receive/borrow (__ $\text{NP}_ {\text{direct}}$ ($\text{NP}_ {\text{recipient}}$) )
18. caz̹ul: put (__ NP PP)
19. rūq: pull (__ NP)
20. rūx: push (__ NP)
21. fāfur: fight (__ NP)
22. mirja: kill/murder (__ NP)
23. kuris: create/build (__ NP)
24. θazāx: destroy/break (__ NP)
25. mot: control/rule/govern (__ NP)
26. nvalīpk: go/move (__)
27. zekʰyupl: know (__ NP/CP)
28. gecbaqt: stay/remain (__)
29. pamef: follow (movement) (__ NP)
30. vepn̹iw: lead, as in to lead someone/a group (__ NP)
31. ohiz: command/order (__ NP)
32. jūhūs: swim (__)
33. ybles: fly (__)
34. waro: crawl (__)
35. fūvas: jump (__)
36. pīson: wander/roam (__)
37. goōni: sit (__)
38. elŋāzu: stand (__)
39. leyfa: lean (__ AdvP)
40. piosc: hold/carry (__ NP)
41. ðajama: drop (__ NP)
42. qix: throw (__ NP)
43. dejʰō: change/turn (__ NP (PP) )
44. seiba: open (__ NP)
45. abies: close (__ NP)
46. wumīlŋe: cover (__ NP)
47. vikom: uncover (__ NP)
48. āges: see/look/watch/ (__ NP)
49. fsares: hear/listen (__ NP)
50. nomeŋ: smell (__ NP)
51. lūgāmi: taste (__ NP)
52. kegat: touch (__ NP)
53. kōgset: think (__ NP/CP)
54. tlafos̹ec: believe (__ NP/CP)
55. θyāxcu: understand (__ NP/CP)
56. favāse: remember (__ NP/CP)
57. savāfe: forget (__ NP/CP)
58. hōjīs: doubt (__ NP/CP)
59. gyavp: guess (__ NP/CP)
60. fede: decide (__ NP/CP)
61. laqŋog: choose/select (__ NP/CP)
62. būsdec: dream (__ PP/CP)
63. reða: read (__ NP/CP)
64. face: promise (__ NP/CP)
65. l̹uās: show (__ NP/CP)
66. puven: warn (__ NP/CP) 
67. feðla: want/desire/hope/wish (__ NP/PP/CP)
68. ecol: need (__ NP/PP/CP)
69. ŋeya: enjoy (__ NP)
70. ayeŋ: suffer (__ NP)
71. imis̹: laugh (__)
72. d̪ijīcʰā: cry/weep (__)
73. zice: smile (__)
74. cize: frown (__)
75. itʰōk: work (__)
76. yadi: play (__)
77. vāsklo: rest (__)
78. hempīs: try/attempt (__)
79. an̹θes: start/begin (__ NP)
80. ōmðes: end/stop/finish (__ NP)
81. bewūp: continue (__ NP)
82. pīkīzī: wait; to stop temporally (__ PP)
83. xewilo: help (__ NP)
84. qivema: hinder (__ NP)
85. gohus: share (__ NP/PP)
86. yimad̪: meet (__ NP/PP)
87. yuni: join/stick/connect (__ NP)
88. yat̪a: separate/split/remove (__ NP)
89. jirī: save (__ NP)
90. bost̪ʰe: hurt/injure (__ NP)
91. safit̪ʰe: protect (__ NP)
92. klūsa: obey (__ NP)
93. begʰa: wake/wake up (__)
94. fofira: breathe (__ NP)
95. hāopīc: grow/increase (__)
96. zōrtl̹ej: hunger/thirst (__)
97. pesca: use (__ NP)
98. sŋujeva: spit (__ PP)
99. gage: vomit (__ PP)
100. gʰōsmū: heal (__ NP)
101. koθetl: sicken (__ NP)
102. vewīū: wash/bathe (__ NP)
103. r̹ekos: cut (__ NP)
104. leiŋx: prepare (__ NP)
105. īloux: mix (__ NP (PP) )
106. debour: fill/complete (__ NP)
107. āt̹ole: empty (__ NP)
108. meoilc: decrease (__ NP)
109. vīepθo: cause/reason (__ NP)
110. wiqe: allow/permit (__ NP)
111. xiwe: refuse/prohibit/prevent (__ NP)

## Nouns

1. lnt: person
2. lohōn: place
3. inwats: dog
4. miyas̪: cat
5. alŋo: human
6. gehifsk: animal
7. rīncā: noun
8. pʰlūvi: verb
9. wyaniq: adjective
10. vinfne: adverb
11. gōazī: food
12. linet: language
13. obaz̪pa: planet
14. priōj: star
15. degau: galaxy
16. nocebla: tree
17. zinpl̹ūv: water
18. θhk: fire 
19. ðot̪gbe: house/home
20. iyocv: building
21. nipla: parent
22. impel: sibling
23. kyogūg: grandparent from father's side
24. gūmet̪ʰi: grandparent from mother's side
25. kāŋert: biological aunt/uncle from father's side (blood-related to your father—and by extension—you)
26. n̹amīo: biological aunt/uncle from mother's side (blood-related to your mother—and by extension—you)
27. kekufil: non-biological aunt/uncle from father's side (married to/in a relationship with your father's aunt/uncle)
28. cōqaŋp: non-biological aunt/uncle from mother's side (married to/in a relationship with your mother's aunt/uncle)
29. plsov: cousin from father's side
30. ufiwn: cousin from mother's side
31. yt̪ʰeg: sister's child
32. jʰāmāpk: brother's child
33. kus̹o: child/kid
34. l̪oufag: teenager
35. yapīlyo: family
36. cek: have a relationship with someone. With "pye": it's "pyecek" which means friend. With "ban": it's "bancek" which is enemy. Cek on it's own means a neutral relationship with someone
37. r̹ūkem: head
38. āpc: neck
39. dokhō: torso
40. iyat: hand
41. himla: arm
42. cūlastθe: leg
43. pʰata: foot
44. jijʰr: hair
45. sapfda: organ
46. pybī: lip
47. d̪īt̪f: teeth
48. vladū: finger/toe
49. l̹ūpa: penis
50. syateb: testicles
51. himov: vagina
52. t̹ad̪ek: bone
53. gwis: poop/feces 
54. cībstu: pee/urine
55. wndofi: name
56. z̹adðo: color
57. sepica: mass/matter
58. bxūce: insect/bug
59. dapŋōt: land
60. husfla: space/region; as in the area where things can exist and move.
61. ibin: time
62. kdo: day
63. gesce: hour
64. jytkil: minute
65. vanta: second
66. ŋiogpa: week
67. mīroyi: month
68. cʰāōvz: year
69. kwer: bird
70. d̪lof: fish
71. xupek: muscle
72. n̹ipola: chicken/hen/rooster
73. muqiw: cow/bull
74. sozoib: goat
75. otoyi: pig
76. hiadlā: bread
77. fīgan: rice
78. wōlnze: salt
79. hyame: flower
80. z̪wiket: monkey
81. tegec: gorilla
82. psāld: chimpanzee
83. ekdsa: blood
84. jūla: tiger
85. θobki: lion
86. cʰumb: panther
87. ŋībōs: cheetah
88. l̹ojre: jaguar
89. pricn: leopard
90. ymawe: elephant
91. sūzxe: snake
92. wimlo: lizard
93. tyeki: crocodile
94. carg: alligator
95. ninfe: frog
96. ouqem: crab
97. vult: hippopotamus
98. cejis: rhinoceros
99. līmpsta: rabbit/bunny
100. huŋrpe: wolf
101. kiyt̪: fox
102. ez̪il: whale
103. uace: shark
104. plārf: dolphin
105. īŋyōl: squid
106. r̹ūmpe: octopus
107. qwu: shrimp
108. s̹ez̹n̹: lobster
109. flya: apple
110. caher: banana
111. θimat: orange, as in the fruit
112. yūkej: watermelon
113. targī: grape
114. ŋefsā: pear
115. klpa: nut
116. wōje: pumpkin
117. luz̪: meat
118. yuirl: music/song
119. kurutsi: carrot
120. simsa: onion
121. von̹tlī: potato
122. pʰim: fruit
123. kulsk: vegetable
124. yot̪ʰarpas: system
125. entlodl: idea
126. kemcʰjahyu: lie; the opposite of the truth
127. ūnvyefz̪o: truth
128. byand: shape
129. s̪gip: size
130. opva: age
131. kiā: symbol/letter
132. yāz: word
133. fircū: moon/natural satellite
134. atanva: peace
135. hyolvu: energy
136. mut̪ʰon: method
137. fyane: fairness

## Adjectives

1. viven: white
2. kicm: black
3. pirvyo: red
4. teja: blue
5. huem: green
6. wilo: yellow
7. t̪ʰores: orange, as in the color
8. dīkpe: purple
9. īlyōnc: gray
10. vapst: brown
11. lit̪a: magenta
12. erxe: dark green (seen as a different color than green \[huem] in Magvo-Stellarean)
13. bīrdf: yellow-green (seen as a different color than green \[huem] and yellow \[wilo] in Magvo-Stellarean)
14. kis̹pa: cyan
15. delos: small/little/tiny/minuscule
16. hilo: big/gigantic/enormous/huge
17. glis: gassy/gaseous; the space between atoms are wide
18. weqī: liquid; the space between atoms are narrow
19. uyot: solid; the space between atoms are near-absent
20. ūpjn: elderly old, looks old (like a grandparent)
21. evlt: middle-aged old, around like 40+
22. fet: adult old, around 25+
23. pōce: young adult old, around 18+
24. kipo: teenage young, around 13+
25. pemp: kid young, around 5+
26. īlkūt: baby young
27. mnb: tall
28. glā: short
29. pjaer: curvy
30. yibjad: hot
31. okno: cold
32. hyōl: medium temperature
33. fīāml: metal
34. pipo: cute/adorable
35. sito: stone
36. pyām: wood
37. yopik: ancient
38. jʰed: modern
39. vāpānā: futuristic
40. plo: feeling neither happy nor sad; neutral. With "pye-" and "ban-": "pyeplo" means happy and "banplo" means sad
41. s̪it̪i: scared
42. ŋware: angry
43. āt̪ʰūz: surprised
44. xāsʰe: smart
45. l̪ūqa: dumb/stupid/idiot
46. d̪ʰoem: average intelligent
47. wiyon: pretty/beautiful/good looking
48. xavlū: ugly
49. ðīdgi: average looking
50. θeōc: interesting
51. gokzʰa: boring
52. māojkce: important
53. cūhaskxo: unimportant
54. yeqa: easy
55. bilenf: hard, as in difficulty
56. oθo: not easy nor hard; somewhere in the middle
57. ulna: gold
58. bavstyi: copper
59. qenti: silver
60. t̪inag: north
61. ðōta: south
62. ūfda: east
63. bevpīzʰe: west
64. stōn: clean
65. cībha: messy
66. wmūq: neither clean nor messy; somewhere between
67. zlūkope: opposite
68. mupul: same
69. cʰiql̪e: strong
70. juvg: weak
71. tanter: averaged-strength

## Adverb

1. dukis: degree adverb that makes the verb/adj/adv too little in intensity
2. ofsan: degree adverb that makes the verb/adj/adv barely enough in intensity
3. yep: degree adverb that makes the verb/adj/adv low in intensity
4. bāŋī: degree adverb that makes the verb/adj/adv mid in intensity
5. zerito: degree adverb that makes the verb/adj/adv high in intensity
6. exaiv: degree that makes the verb/adj/adv extremely high in intensity
7. hlas: degree adverb that makes the verb/adj/adv full in intensity
8. cʰisl: degree that makes the verb/adj/adv excessive in intensity
9. vaz̹: degree adverb that makes the verb/adj/adv sufficient/enough intensity
10. wel: comparative degree adverb (commonly not used when there is virto)
11. θīno: equative degree adverb (commonly not used when there is oθiv)
12. wūsyil: superlative degree adverb.
13. yagir: quickly
14. l̪ʰahin: slowly
15. xaj: medium-paced/medium-speed
16. ksal̹: says that the verb/adjective/adverb happened just recently ("now" in english)
17. eyð: says that the verb/adjectives/adverb happened not very recently/a long time ago.
18. d̪ʰācqo: says that the speaker is certain about the verb happening
19. fiwozr: says that the speaker is uncertain about the verb happening
20. egt̪ix: recklessly
21. n̪asevj: carefully
22. pepiari: neither recklessly nor carefully; somewhere between 
23. rʰop: suddenly
24. bimōŋ: loudly
25. māts̹is: quietly
26. ejen: neither loudly nor quietly, somewhere in between
27. ðitʰu: hesitantly
28. gʰīŋ: confidently (opposite of ðitʰu)
29. ūlfʰa: neither hesitantly nor confidently, somewhere between
30. hdel: never
31. tyoji: very rarely
32. koxkʰi: rarely, more than tyoji
33. ŋʰepʰi: occasionally/sometimes
34. lūpek: commonly/usually
35. ocʰi: more than commonly
36. pint: always

# Derivational Morphemes (Affixes)

Note that Magvo-Stellarean doesn't use hyphens to mark affixes, they just group them with the root word.

1. mela-: makes the noun have the male gender.
2. fila-: makes the noun have the female gender.
3. pye-: says that the root is good in the view of the speaker; whether that be in quality, quantity, morality, ethics, methods or in any other way
4. ban-: says that the root is bad in the view of the speaker; whether that be in quality, quantity, morality, ethics, methods or in any other way
5. -ōn (from loh**ōn**): indicates that a noun is a place; used in country names, city names, town names or in any place name.
6. -ko (from ā**ko**): turns a root into a noun, a noun that does the root word; for example savartko means "teacher" from savart (to teach) and -ko
7. -mi (from fi**mi**): turns a root into a noun, a noun that exists with the quality of the root word; for example fimimi means "being/thing' from fimi (to be/exist) and -mi
8. -vi (from pʰlū**vi**): turns a root into a verb; for example: yuirlvi means to sing from yuirl (music) and -vi
9. -iq (from wyan**iq**): turns a root into an adjective; for example luz̪iq means "fleshy" from luz̪ (meat) and -iq
10. -ne (from vinf**ne**): turns a root into an adverb; for example: hāopīcne means "increasingly" from hāopīc (grow/increase) and -ne
11. -odl (from entl**odl**): indicates that a noun is an ideology
12. zlū- (from **zlū**kope): turns the root the opposite meaning of said root.
13. xek-: says that the root is the same but lacks some qualities so it isn't fully the root.

# Interjections

Interjections are extra-syntactical words; they do not fit into any slot given in Magvo-Stellarean's PS rules and is either it's own sentence or within another sentence. Magvo-Stellarean's interjection has it's own syntax and it varies by interjection.

1. yīr: confirms a statement is true (within the speaker's knowledge); for example: "t̪ʰed̪a nīr fās gōazī vyīn?" "yīr, t̪ʰed̪a nīr fās gōazī", "dar leŋf ŋōl parisōn vyīn?" "yīr, es leŋf ŋōl parisōn" ("yes" in english). Comes before a sentence
2. nīr: says a statement is false (within the speaker's knowledge); for example: "t̪ʰed̪a nīr fās gōazī vyīn?" "nīr, t̪ʰed̪a fās gōazī", "dar leŋf ŋōl parisōn vyīn?" "nīr, es leŋf ŋōl lōndōn" ("no" in english). Comes before a sentence
3. θove: greeting/welcoming someone you just met currently; regardless of knowing them ("hello"/"hi" in english). Comes before a sentence
4. cesu: makes the sentence (usually imperative) softer/polite; usually not required but polite to add ("please" in english). Comes before or after a sentence
5. kelxa: expresses gratitude over someone else's action ("thank you/thanks" in english. Comes before a sentence
6. qōge: response particle. Shows that the speaker is listening to the listener (the one who is talking) or agrees to do what the listener told them to do ("okay" in english). Comes before a sentence
7. xōnc: opposite of qōge in the agreeing sense; disagrees to do what the listener told them to do. Comes before a sentence
8. io (can be repeated over and over): shows that the speaker is laughing ("ha"/"haha" in english). Comes before or after a sentence.
9. ekūc: hesitation marker ("um/uh" in english)
10. peŋia: shows joy or satisfaction
11. ŋart: shows sadness, dissatisfaction or frustration

# Compound Words

# Continent Names

1. esiōn: Asia
2. yuropōn: Europe
3. āfrikōn: Africa
4. amerikon: America
5. os̹iāniōn: Australia/Oceania
6. āntartikōn: Antarctica

# Country Names
