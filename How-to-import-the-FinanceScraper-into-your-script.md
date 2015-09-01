To make FinanceScraper work with your current code, you just have to import properly.

The project is defined as a single package that contains all the files in one folder. Follow the below steps to make it work.

1. Copy the FinanceScraper folder to the same folder where your main script is located.
2. In your script add the following lines to import the FinanceScraper package:

`from FinanceScrapper.yahoo.scrape import *`