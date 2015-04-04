Navigate to crawlers directory

open sites_to_crawl.txt and update website list to crawl, i've added 2 sites

# crawling & indexing

/var/bin/python crawl.py

You shud see the following msg on the console, upon successful completion

Finished Crawling..
Finished Indexing..

# raw dumps will get stored in html_dumps dir

indexed data can be found in search_index.json

# to search for hotel keyword across websites

python search.py hotel

