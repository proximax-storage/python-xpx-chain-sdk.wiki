### Get namespace information

- Following parameters required:
  - **NamespaceID** - namespace identifier to get info about

```python
from xpxchain import models
from xpxchain import client

ENDPOINT = '//localhost:3000'

public_key = '0EB448D07C7CCB312989AC27AA052738FF589E2F83973F909B506B450DC5C4E2'
nonce = 1234

account = models.PublicAccount.create_from_public_key(public_key, models.NetworkType.MIJIN_TEST)
mosaic_id = models.MosaicId.create_from_nonce(models.MosaicNonce.create_from_int(nonce), account)

with client.MosaicHTTP(ENDPOINT) as http:
    mosaic_info = http.get_mosaic(mosaic_id)
    print(mosaic_info)
```
