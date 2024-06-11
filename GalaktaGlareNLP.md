**GalaktaGlareNLP Package Documentation**

*Welcome to the documentation for GalaktaGlareNLP, a Go package designed for natural language processing tasks. This package provides functions for common NLP operations such as text preprocessing, tokenization, and basic linguistic transformations.*

### Overview

The GalaktaGlareNLP package offers a set of functions to handle text data for natural language processing tasks. These functions include:

1. Lowercase: Convert text to lowercase.
2. RemovePunctuation: Remove punctuation marks from text.
3. Tokenize: Split text into tokens.
4. RemoveStopWords: Remove stopwords from text.
5. Lemmatize: Lemmatize words based on provided lemmatization rules.
6. Stem: Apply stemming to words based on provided stemming rules.

### Functions

#### Lowercase

```go
func Lowercase(text string) string
```

This function takes a string input and returns the same text with all characters converted to lowercase.

**Example:**
```go
input := "Hello World"
output := Lowercase(input)
// output: "hello world"
```

#### RemovePunctuation

```go
func RemovePunctuation(text string) string
```

This function removes all punctuation marks from the input text.

**Example:**
```go
input := "Hello, World!"
output := RemovePunctuation(input)
// output: "Hello World"
```

#### Tokenize

```go
func Tokenize(text string) []string
```

Tokenize splits the input text into individual tokens (words).

**Example:**
```go
input := "Hello World"
output := Tokenize(input)
// output: ["Hello", "World"]
```

#### RemoveStopWords

```go
func RemoveStopWords(tokens []string, stopWords map[string]bool) []string
```

This function removes stopwords from a list of tokens based on a provided stopwords dictionary.

**Example:**
```go
tokens := []string{"I", "am", "not", "interested", "in", "this"}
stopWords := map[string]bool{"I": true, "am": true, "in": true, "this": true}
output := RemoveStopWords(tokens, stopWords)
// output: ["not", "interested"]
```

#### Lemmatize

```go
func Lemmatize(word string, lemmatizationRules map[string]string) string
```

Lemmatize transforms words into their base or dictionary form using provided lemmatization rules.

**Example:**
```go
word := "running"
lemmatizationRules := map[string]string{"running": "run", "ate": "eat"}
output := Lemmatize(word, lemmatizationRules)
// output: "run"
```

#### Stem

```go
func Stem(word string, stemmingRules map[string]string) string
```

Stemming reduces words to their root form using provided stemming rules.

**Example:**
```go
word := "running"
stemmingRules := map[string]string{"running": "run", "ate": "eat"}
output := Stem(word, stemmingRules)
// output: "run"
```

### Conclusion

GalaktaGlareNLP provides a versatile toolkit for text preprocessing and basic linguistic transformations in Go. By leveraging these functions, developers can streamline their NLP pipelines and focus on higher-level tasks such as text analysis and modeling.