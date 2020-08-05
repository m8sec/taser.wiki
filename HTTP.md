## Simple Web Requests
Taser's standard ```web_request()``` function uses the requests library to create a single session to connect to the target. In doing so, users can take advantage of the following features: such as:
 
* ```method (GET)``` - Define the default verb used for the request.
* ```randomize_agent (True)``` - Automatically randomize the user agent value.
* ```headers ({})``` - Add custom headers.
* ```timeout (4)``` - Connection timeout limit.
* ```proxies ([])``` - Provide an array of proxies to be randomized for the request.
* ```redirects (True)``` - Follow redirects while making the HTTP request
* ```max_retries (0)``` - Max retries on connection or proxy error. This uses a custom retry function as the built-in requests ```Retry``` does not support issuing a new proxy.. 

```python
from taser.proto.http import web_request

resp = web_request('https://example.com', proxies=['127.0.0.1:8080'])    # Single proxy for use with BurpSuite
print(resp.status_code)

# ------ Output ------
200
```

#### Proxy Rotation Example
```python
from taser.proto.http import web_request

resp = web_request('https://example.com', max_retries=2, proxies=['socks4://1.1.1.1:8080','socks5://2.2.2.2:8080','socks5://3.3.3.3:8080'])
print(resp.status_code)

# ------ Output ------
200
```

## Creating Web Sessions
When performing activities such as search engine scraping and web spidering, or accessing resources behind an authentication, it may be helpful to save state. To make this easier, Taser has a simple ```WebSession``` class. This accepts the same arguments as previously listed, but allows ```headers``` and ```keep_alive``` values to be set as class variables. 
* ```headers ({})``` - Add custom headers.
* ```keep_alive (True)``` - Set keep alive value in class init.

```python
from taser.proto.http import WebSession

s = WebSession(headers={'User-Agent':'github\Taser', keep_alive=True)
try:
    resp = s.web_request('http://example.com', randomize_agent=False)
    print(resp.status_code)
finally:
    s.close

# ------ Output ------
200
```

### Data Parsing / URL Modifications / & More
The ```taser.proto.http``` file contains several methods that can aid in extracting data from HTTP responses or modifying URLs. If this is required in future tooling, it is recommended to checkout the [source code](https://github.com/m8r0wn/taser/blob/master/taser/proto/http/__init__.py) for further functionality.
