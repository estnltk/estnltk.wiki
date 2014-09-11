# JSON-style data structure

We decided to store the text in a [JSON](http://en.wikipedia.org/wiki/JSON)-style data structure, that is basically a composition of dictionaries and lists. The main advantage is that JSON is in nature hierarchial like text that is composed of paragraphs, sentences and words. But JSON also has lists, which can be used to store, for example, multiple morphological analysis variants for the same word.

## Text representation

We represent everything that is related to the text in the documents as a node using following attributes:

1. ```text``` - the plain text version as it was in the original
2. ```start``` - the absolute start index, where ```text``` is in the original document.
3. ```end``` - the absolute end index, where ```text``` ends in the original document.
4. ```rel_start``` - relative start index, where ```text``` starts in its parent container.
5. ```rel_end``` - relative end index, where ```text``` ends in its parent container.

It seems like a lot of over-head for representing a single block of text, but it makes it easy to see where each text block lies in the original document and its parent. But you do not need to access the parent to see the relevant text as it is already stored in the node.

As an example, here is JSON version of sentence _Eesti Vabariik on riik Põhja-Euroopas_.

```
{'start': 0,
 'end': 38,
 'rel_start': 0,
 'rel_end': 38,
 'text': u'Eesti Vabariik on riik P\xf5hja-Euroopas.',
 'words': [{'end': 5,
            'rel_end': 5,
            'rel_start': 0,
            'start': 0,
            'text': u'Eesti'},
            {'end': 14,
            'rel_end': 14,
            'rel_start': 6,
            'start': 6,
            'text': u'Vabariik'},
            {'end': 17,
            'rel_end': 17,
            'rel_start': 15,
            'start': 15,
            'text': u'on'},
            {'end': 22,
            'rel_end': 22,
            'rel_start': 18,
            'start': 18,
            'text': u'riik'},
            {'end': 38,
            'rel_end': 38,
            'rel_start': 23,
            'start': 23,
            'text': u'P\xf5hja-Euroopas.'}
```

We see that the ```start``` and ```end``` positions for the sentence are 0 and 38 respectively. As it is the root element, 0 is the start and the text length 38 is the end.

**Important** thing now is that we use ```words``` attribute to store the words as a list. This is what we always use by default.

## Importing plain text data.

Estnltk has ```PlainTextDocumentImporter``` class, which can be used to transform plain text documents to JSON format documents. The tokenization assumes that paragraphs are separated by one or more newlines by appying [NLTK](http://www.nltk.org/) [StringTokenizer](http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.api.StringTokenizer). The sentences are tokenized using [PunktSentenceTokenizer](http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.punkt.PunktSentenceTokenizer) for Estonian language. The words are tokenized by [PunktWordTokenizer](http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.punkt.PunktWordTokenizer) instance.

To initiate an improter, use following code. Note that Estnltk assumes always the input be in ```unicode``` for Python 2.x versions and ``str`` for Python 3.x versions.
```
from estnltk import PlainTextDocumentImporter
importer = PlainTextDocumentImporter()
```

The ```PlainTextDocumentImporter``` implements ```___call___``` method, so the instances can be used as functions:

```
json_document = importer(plaintext_document)
```

You can nest the resulting JSON documents in any way you want. You might store a full corpus as a list of documents, a list of subcorpora etc. The Estnltk module is designed so you could most of the time ignore the structure of the corpus as it uses [jsonpath-rw](https://pypi.python.org/pypi/jsonpath-rw) queries to find relevant portions of information in the corpus. The main exception is not to reuse attribute names that are reserved to denote certain information such as **words** attribute to denote sentence words.

### Using custom tokenizers.

The ```PlainTextDocumentImporter``` class can initiated with keyword arguments to override default tokenization options. The available parameters are
        
* paragraph_tokenizer: http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.api.StringTokenizer
     Tokenizer used to create paragraphs.
* sentence_tokenizer: http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.api.StringTokenizer
     Tokenizer used to create sentences.
* word_tokenizer: http://www.nltk.org/api/nltk.tokenize.html#nltk.tokenize.api.StringTokenizer
     Tokenizer used to create words.

