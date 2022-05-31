Fandom pages with a namespace of 0 (and user pages) are treated as FandomArticles.

## Create a FandomArticle instance
```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider");
```

<b>Important: If you want to retrieve article images, sections or languages you would need to `.build()` the article first!</b>

```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider").build();
System.out.println(flynn.title + " has " + flynn.getSections().length + " sections, " + flynn.getImages().length + " images and is available in " + flynn.getLanguages().length + " different languages.");
```


## Get text
There are three different types of text provided by the library.
### Plain
The first type is the most practical one. It returns text in its raw form:
```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider");
System.out.println(flynn.description);
```
Returns:
"'Eugene Fitzherbert' (better known as 'Flynn Rider') is the deuteragonist of Disney's 2010 animated feature film, 'Tangled'. A swashbuckler known for his charm and quick-wit, Flynn made a name for himself as a notorious thief. In a turn of events following years of travel and plunder, however, he experienced a change of heart upon falling in love with Rapunzel, the lost princess of Corona.".

This type of text is not provided by the official APIs and is converted by the library itself. Therefore minor format errors might occur.
### WikiText
The second type is the original wikitext:
```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider");
System.out.println(flynn.wikitextDescription);
```
The output even contains boxes and templates.
### HTML
The third type is HTML:
```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider");
System.out.println(flynn.htmlDescription);
```
The output is rather abstract and therefore often unpractical and not useful.
### Receive text of a section
```java
Fandom fandom = new Fandom("disney.fandom.com");
FandomArticle flynn = fandom.getArticle("Flynn Rider").build();
System.out.println(flynn.getSection(0).getWikitextText());
```