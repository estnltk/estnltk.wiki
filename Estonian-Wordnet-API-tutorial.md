# Estonian WordNet API

## About
Estonian WordNet API provides means to query Estonian WordNet. WordNet is a network of synsets, in which synsets are collections of synonymous words and are connected to other synsets via relations. For example, the synset which contains the word "koer" ("dog") has a generalisation via hypernymy relation in the form of synset which contains the word "koerlane" ("canine").

Estonian WordNet contains synsets with different types of part-of-speech: adverbs, adjectives, verbs and nouns.

## Resemblance
Given API is on most parts in conformance with [NLTK WordNet's API](http://www.nltk.org/howto/wordnet.html). However, there are some differences due to different structure of the WordNets.
* Lemma classes' relations return empty sets.
 * Reason: In Estonian WordNet relations are only between synsets.
* No verb frames
 * Reason: No information on verb frames.
* Only path, Leacock-Chodorow and Wu-Palmer similarities
 * No information on Information Content
