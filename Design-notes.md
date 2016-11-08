**Digital equivalent of post-it notes**
This is a note of things to do in the code. 

* Note page numbers but discard them from the text. Hits should be tagged with the report's page number as well as the scanned page number.

* Read the whole corpus and search for non-ASCII characters. Use the results to spec out a pre-processor. Other pre-processing things to consider include: keeping track of page numbers; hyphens and split lines; sentences ending on the next page; archaic spellings.

* Collocation with NLTK will be usful.
NLTK book available online - http://www.nltk.org/book/

* SQLite - an easy to use database. See the documentation on sqlite for usage instructions. To access the database file use Db Browser for Sqlite. Download this from http://sqlitebrowser.org/


* Multiprocessing - The code is CPU intensive and runs much faster on a multicore CPU. To leverage the multiple cores - concurrent.futures library in python was used.


**Mapping ideas and resources to consider**

1. The 1745 Roque map used on LocatingLondon, which has a full geocoder/gazetteer available, can be considered.
2. Perhaps using a modern geocoder for a first pass, then checking manually and setting any locations not matched from the modern coding by using a 19thC georeferenced map.
3. Check Layers of London and follow their progress.
4. CARTO
5. Leaflet
6. London Street Views 1840 http://crowd.museumoflondon.org.uk/lsv1840/
7. London Low Life http://www.amdigital.co.uk/m-products/product/london-low-life/detailed-information/
8. Historical maps: http://www.visionofbritain.org.uk/maps/index.jsp
9. GIS of the Ancient Parishes of England and Wales, 1500-1850: http://ckan.data.alpha.jisc.ac.uk/dataset/4828
10. American Panorama http://dsl.richmond.edu/panorama/ (their GitHub repo to check)

## Game: Save the Candy Street. E3.
We are developing a browser game to promote learning regarding London’s smells in the 19th century. The game works by transporting the player to a street in East London surrounded by “disease-causing” smells and various diseases. 