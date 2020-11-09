# What can be found in this repository.

This repository has been made to realize the PRA1 from the subject "Tipología y ciclo de vida de los datos", for the online university "UOC".

The work consist in one small web scrapping program that scrappes the website https://datosmacro.expansion.com/ in order to obtain data about the price of oil by 3 different indexes (OPEC, Brent and West Texas), the resulting dataset from that scrapping, the visualization of the dataset and a pdf document reequired by the UOC's professor.

The website datosmacro is offered by the economics focused newspaper "Expansion" (https://www.expansion.com/), to obtain macro economics information to be used by people from the financial and economical world.

Developed by Josu Alonso Castanedo and Emmanuel Rodríguez Belmonte.

## 1. Dataset oil_prices.csv.

The dataset consist in the date (from January 1st 2000 to October 31st 2020) and the price of oil by 3 different indexes:

* **OPEC**: The price at which the Orgnaization of the Petroleum Exporting Countries, formed by Qatar (1961), Indonesia (1962), Libya (1962), the United Arab Emirates (1967), Algeria (1969), Nigeria (1971), Ecuador (1973), Gabon (1975), Angola (2007), Equatorial Guinea (2017) and Congo (2018) sells the oil. More info at: https://www.opec.org/opec_web/en/.

* **Brent**: The price at which the northern european countries sell the oil. More info at: https://www.ig.com/en/glossary-trading-terms/brent-crude-definition.

* **WTI**: West Texas Intermediate. The price at which the Texas state and the south of Oklahoma sell the oil. More info at: https://www.investopedia.com/terms/w/wti.asp.

The dataset is licensed under CC4NC and can be found in Zenodo (https://zenodo.org/record/4245213#.X6mCmmhKjIU) with the DOI 10.5281/zenodo.4245213.

Can be found at the folder `data/`.

## 2. The scrapping program code.

Consists in a small program that gets the information provided by the source https://datosmacro.expansion.com/ in this 3 sites:

1. https://datosmacro.expansion.com/materias-primas/opec for OPEC prices.
2. https://datosmacro.expansion.com/materias-primas/brent for Brent prices.
3. https://datosmacro.expansion.com/materias-primas/petroleo-wti for WTI prices.

All of this sites can show data for different dates passing the GET parameter "dr=YYYY-mm" via URL.

To do the scrapping we have used Beautiful Soup 4, and used the id's from the main tables, and added it to a global object that we later convert into a numpy array to convert it into a csv file.

Can be found at the folder `src/`.

## 3. Visualization of the dataset.

A simple representation of the dataset, as a time series showing the 3 different prices (OPEC, Brent and WTI), along with the R code to generate it.

Can be found at the folder `visualization/`.

## 4. Document for our professor.

It's a document answering some questions for our professor, located at the folder `pdf/`.