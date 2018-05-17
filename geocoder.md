```python

import hashlib
import urllib
from collections import OrderedDict

def baidu(address):
    params = {
        'address':address,
        'output':'json',
        'ret_coordtype': 'wgs84ll',
        'ak':'UQhiKBfDgUVjEglel5pGATILdfL0VHHw',
        'city':'上海市'
    }
    city = params['city']
    params.pop('city')
    params['address'] = city + params['address']
    
    security_key='Snnbsa3b1SwTVWkjiNzlm8QZzbt2jOs2'
    
    ordered_params = sorted([(k, v) for (k, v) in params.items() if v])
    params = OrderedDict(ordered_params)
    
    
# urlencode with Chinese symbols sabotage the query
    from urllib.parse import urlencode, quote, quote_plus
    base_url = '/geocoder/v2/'
    params2 = params.copy()
    address = params2.pop('address')
    final_url = base_url + '?address=' + address + '&'+ urlencode(params2)
    encoded_url = quote(final_url, safe="/:=&?#+!$,;'@()*[]")
    signature = quote_plus(encoded_url + security_key).encode('utf-8')
    encoded_signature = hashlib.md5(signature).hexdigest()
    
    params['sn'] = encoded_signature

    url = 'http://api.map.baidu.com/geocoder/v2/'
    
    apir = requests.get(url, params=params)
    return apir.json()

```