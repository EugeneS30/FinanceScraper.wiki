To make FinanceScraper work with your current script, you will have to import it properly.

The project is defined as a single package that contains all the files in one folder. Follow the below steps to make it work.

1. Copy the FinanceScraper folder to the same folder where your main script is located.
2. In your script add the following lines to import the FinanceScraper package:
`import sys`
`from os import path`
`sys.path.append( path.dirname( path.dirname( path.abspath(__file__) ) ) )`

`from FinanceScrapper.yahoo.scrape import *`