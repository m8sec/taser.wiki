# Creating a Spider
Taser's web spider was designed to be fast and effective, yet modular to allow for easy customization. The follow provides two example of the the spider can be used:
* ```depth (2)``` - Max depth to spider on site.
* ```timeout (30)``` - Max timeout before spider is recalled, use ```0``` for **No** timeout.
* ```conn_timeout (3)``` - Timeout per-request.
* ```proxies ([])``` -  Use proxies/ proxy rotation while spidering.

### Standard Implementation 
```python
```python
import threading
from time import sleep
from taser.proto.http.spider import Spider

s = Spider('https://www.example.com', depth=2, timeout=30, conn_timeout=3, proxies=['127.0.0.1:8080'])
s.spider()

# ------ Output ------
[URL] https://www.example.com => https://www.example.com/login
[URL] https://www.example.com => https://www.example.com/Home
[EMAIL] https://www.example.com => john.doe@example.com
[SUBDOMAIN] https://www.example.com => https://account.example.com/
``` 

### Threading
```python
import threading
from time import sleep
from taser.proto.http.spider import Spider

s = Spider('https://www.example.com', depth=2, timeout=30, conn_timeout=3, proxies=['127.0.0.1:8080'])
s.start()

while threading.active_count() > 1:
    sleep(0.05)

# ------ Output ------
[URL] https://www.example.com => https://www.example.com/login
[URL] https://www.example.com => https://www.example.com/Home
[EMAIL] https://www.example.com => john.doe@example.com
[SUBDOMAIN] https://www.example.com => https://account.example.com/
``` 


# Customizing the Spider
Modify the spider through inheritance to create custom functionality. While this is only one example, checkout the [source code](https://github.com/m8r0wn/taser/blob/master/taser/proto/http/spider.py) to override additional methods:

```python
import threading
from time import sleep
from taser import printx
from taser.logx import setup_fileLogger
from taser.proto.http.spider import Spider

class MySpider(Spider):
  def __init__(self, url, fileLogger, depth, timeout, conn_timeout, proxies):
    Spider.__init__(self, url, depth, timeout, conn_timeout, proxies)
    self.logger = fileLogger

  def outputHandler(self, url, src_url):
    '''
    Method to control which links are reported to the user.
    Modifying method to only look for emails and log to file.
    '''
    if url.startswith('mailto'):
      printx.bullet(url)
      self.logger.info(url)

f = setup_fileLogger('emails.txt')
s = MySpider('https://www.example.com', f, depth=2, timeout=30, conn_timeout=3, proxies=[])
s.start()

while threading.active_count() > 1:
    sleep(0.05)

# ------ Output ------
[URL] https://www.example.com => https://www.example.com/login
[URL] https://www.example.com => https://www.example.com/Home
[EMAIL] https://www.example.com => john.doe@example.com
[SUBDOMAIN] https://www.example.com => https://account.example.com/
```
