# Basic Fulltext Search Engine
## Set up
We use mysqli to connect to the MySQL database in PHP. You can find the login details for this at the top of the 'index.php' file. The username we use for MySQL is: **root** and the password is: **password**. Our database is called '**zoekmachines**'.

## Population
First we created a MySQL table called 'kamervragen'. We tried to populate this with the 40k inserts, however the this gave errors because certain fields were missing on some of the 'moties'. For example, when an answer was missing the insert would error and break. Therefore we wrote a quick python script to convert the 40k csv file to inserts that would not error. It still took a good 10 minutes to add all the data to the database via this method however, so instead we decided to test the search engine on the 1k file first.

## Creating the search engine
After reading the tutorial on full-text search we turned our 'titel', 'vraag' and 'antwoord' columns into Full-text columns. This allows us to search for words in the text efficiently. Our basic query for this looks like:

    SELECT * FROM kamervragen WHERE MATCH(titel, vraag, antwoord) AGAINST ('query')

Now we simply requested the result of that query and displayed the titles of them in a list under results. It turned out however, that about half of the titles were missing in the data, and so there were a lot of empty results, where the query was in the question or answer, but the title of that document was empty.

We resolved this by displaying not only the title of the document but also the year and the party. That way people can have at least a little bit of information on the document without seeing a title.

## Facetted search
In order to achieve facetted search we had to change the structure of the retrieval a bit, storing all the results in a list. We could then iterate over the list and extract all the years and parties and tally them up in a dictionary. For example if the following documents were returned:

1. Title: 'A', Year: 1994, Party: CDA
2. Title: 'B', Year: 1994, Party: GroenLinks
3. Title: 'C', Year: 1996, Party: GroenLinks
4. Title: 'D', Year: 1996, Party: PvdA
5. Title: 'E', Year: 1996, Party: PvdA

We can create a year facet containing the years: 1994 (2) and 1996 (3), and the parties: CDA (1), GroenLinks (2), PvdA (2).

We then made these facets anchors that linked back to the same page but appended a GET request to the URL. This allows the code upon reloading to extract the selected year or party and append that to the SQL query. The SQL query could now look something like:

    SELECT * FROM kamervragen WHERE MATCH(titel, vraag, antwoord) AGAINST ('query') AND jaar=1994 AND partij='CDA'
