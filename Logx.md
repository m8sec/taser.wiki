## Console Logging with the TaserAdapter()
Taser integrates with Python's logging module to create custom adapters and handlers for easy output in offensive security tooling. The standard console logger uses the```TaserAdapater()```, which formats and colors the provided output. 

*Should this package be implemented or run on a Windows host, ANSE codes will be ignored to ensure proper output formatting.*

```python
from taser.logx import setup_consoleLogger

logger = setup_consoleLogger(log_level=logging.INFO, logger_name='taser_cli', spacers=[])
logger.info('This bullet will show blue')
logger.success('This bullet will show green')
logger.fail('This bullet will show red')

# ------ Output ------
[*] This bullet will show blue
[+] This bullet will show green
[-] This bullet will show red
```
### Output Formatting
The default parameters for the ```setup_consoleLogger()``` function are shown in the previous example. One area to note is the ```spacers``` parameter. Users can provide an integer array and have their output spaced accordingly. This takes the spacers, in the order provided, and arranges text submitted as an array using ```{<#}```:

```python
from taser.logx import setup_consoleLogger

logger = setup_consoleLogger(log_level=logging.INFO, logger_name='taser_cli', spacers=[25,25])
logger.success([url, title, resp.status_code])

# ------ Output ------
[+] http://example.com       "Example.com | Home"     200
```
For more information on the TaserAdapter and default color scheme, see the code at [cliadpater.py](https://github.com/m8r0wn/taser/blob/master/taser/logx/cliadapter.py).

## File Logging
Taser's ```setup_fileLogger()``` allows reporting of data to a specified file. The example below, demonstrates how this functionality can be integrated into argparse or other cmd parsing modules:

```python
import argparse
from taser.logx import setup_fileLogger, setup_consoleLogger

args = argparse.ArgumentParser()
...
args.add_argument('-r', dest='report', type=str, default=False, help='Create report file')
...
args = args.parse_args()

file_logger = setup_fileLogger(args.report)
file_logger.info('This will only be written to my file if a report argument is provided.')
```

## Database Logging (sqlite only)
The ```setup_dbLogger()``` function uses custom handlers and adapters to easily write log data to a database: 
```python
from taser.db.sqlite import SQLiteDB
from taser.logx import setup_dbLogger

db_obj = SQLiteDB('MyDB.sqlite')

logger = setup_dbLogger(db_obj)
logger.query('INSERT INTO TEST(ID) VALUES(1);')

db_obj.close()
```

### Custom DB Commands
Users can override the built-in adapter to make their own methods:
```python
from taser.db.sqlite import SQLiteDB
from taser.logx import setup_dbLogger
from taser.logx.db_handler import DBAdapter

class MyAdapter(DBAdapter):
    def __init__(self, logger_name='myadapter'):
        DBAdapter.__init__(self, logger_name)

    def add_user(self, msg, *args, **kwargs):
        msg = '''INSERT INTO USERS(USERNAME) VALUES(\'{}\');'''.format(msg)
        self.logger.info(msg, *args, **kwargs)

    def add_item(self, msg, *args, **kwargs):
        msg = '''INSERT INTO ITEMS(ITEM) VALUES(\'{}\');'''.format(msg)
        self.logger.info(msg, *args, **kwargs)


db_obj = SQLiteDB('MyDB.sqlite')

logger = setup_dbLogger(db_obj, adapter=MyAdapter)
logger.add_user('admin')
logger.add_user('guest')

db_obj.close()
```
