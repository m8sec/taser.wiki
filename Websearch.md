# Search Engine Scraping
The ```WebSearch``` class allows for easy Google and Bing search engine scraping. Similar to the [Spider](https://github.com/m8r0wn/taser/wiki/Spider) class, users can execute searches in main or in separate threads.
* ```search_engine (bing)``` - Search engine to use [google|bing]
* ```search_query ('')``` - Search engine query.
* ```timeout (30)``` - Max timeout before search is recalled.
* ```conn_timeout (3)``` - Timeout per-request.
* ```proxies ([])``` - Use proxies/ proxy rotation for each request while searching.

```python
import threading
from time import sleep
from taser.proto.http.websearch import WebSearch

s = WebScraper('bing', 'domain:example.com')
s.start()

while threading.active_count() > 1:
    sleep(0.05)

# ------ Output ------
[BING-RESULTS] http://example.com/001
[BING-RESULTS] https://www.example.com/login
[BING-RESULTS] https://www.example.com/account
[BING-RESULTS] https://blog.example.com/
```

# Customizing the Scraper
This class is also fully customizable through inheritance. An example of this is provided in [examples/searchscraper.py](https://github.com/m8r0wn/taser/blob/master/examples/searchscraper.py), in which the terminal output is modified and provides options for logging search results to a file.