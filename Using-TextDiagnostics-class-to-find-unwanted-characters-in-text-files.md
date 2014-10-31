Often, during preprocessing of text files, we wish to check if the files satisfy certain assumptions. One such possible requirement is check if the files contain characters that can be handled by our application. For example, an application assuming Estonian input might not work with Cyrillic characters. In such cases, it is necessary to detect invalid input.

Estnltk provides `TextDiagnostics` class, that compares input texts against a predefined set of allowed characters. The class can be used for detecting invalid input and also to provide basic overview of "wrong" characters.

### Predefined alphabets

The module contains some predefined alphabets that can be used:

    >>> from estnltk.textdiagnostics import *
    >>> print (EST_ALPHA)
    abcdefghijklmnoprsšzžtuvõäöüxyzABCDEFGHIJKLMNOPRSŠZŽTUVÕÄÖÜXYZ
    >>> print (RUS_ALPHA)
    абвгдеёжзийклмнопрстуфхцчшщъыьэюяАБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ
    >>> print (PUNCTUATION)
    !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~–
    >>> print (DIGITS)
    0123456789
    >>> print (WHITESPACE)
        


    
    >>>

There are also alphabets for Estonian and Russian that include whitespace, digits and punctuation:

    >>> print (ESTONIAN)
    abcdefghijklmnoprsšzžtuvõäöüxyzABCDEFGHIJKLMNOPRSŠZŽTUVÕÄÖÜXYZ0123456789    


    !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~–
    >>> print (RUSSIAN)
    абвгдеёжзийклмнопрстуфхцчшщъыьэюяАБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ0123456789    


    !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~–
    >>> 

## Basic usage

The default alphabet of the `TextDiagnostics` class is Estonian additionally containing whitespace, digits and punctuation. `is_valid(text)` method can be used to check, if the text contains only characters in the alphabet.


    >>> td = TextDiagnostics()
    >>> td.is_valid('Segan suhkrut malbelt tassis, kus nii armsalt aurab tee.')
    True
    >>> td.is_valid('Дождь, звонкой пеленой наполнил небо майский дождь.')
    False
    >>> td_ru = TextDiagnostics(RUSSIAN)
    >>> td_ru.is_valid('Дождь, звонкой пеленой наполнил небо майский дождь.')
    True

## Overview of invalid characters

The `report(texts, n_examples=10, context_size=10, f=sys.stdout)` method can be used to analyze a set of texts and print out the counts of invalid characters with examples.


    >>> texts = ['Kokkuvõte ja soovitused: magada rahulikult.',
    ...          'Kokkuvōte ja soovitused: pole.',
    ...          'Diameeter ø 25cm',
    ...          'Mõōgad ja kilbid']
    >>> 
    >>> td.report(texts)
    Analyzed 4 texts.
    Invalid characters and their counts:
    "ō" 2
    "ø" 1

    For character "ō", found 2 occurrences.
    Examples:
    example 1: Kokkuvōte ja soo
    example 2: Mõōgad ja ki

    For character "ø", found 1 occurrences.
    Examples:
    example 1: Diameeter ø 25cm
