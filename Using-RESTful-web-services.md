### Using REST web services
In this tutorial you will learn different ways of accessing to the web services using different technologies and programming languages. There are several public CellBase RESTful web services you can access, you can also follow the [[Download and Installation]] and [[Load Data Models]] tutorials and access to your own RESTful server using localhost:8080. 

##### Using _curl_
The installation of CellBase web services requires Tomcat 7 to be ready in the server machine. After [[building the CellBase code|https://github.com/opencb/cellbase/wiki/Installation/]], the _cellbase.war_ file should be located at:

`/tmp/cellbase/cellbase-server/target/cellbase.war`

Copy _cellbase.war_ into the Tomcat 7 _webapps_ directory, e.g.:

```
cp /tmp/cellbase/cellbase-server/target/cellbase.war /var/lib/tomcat7/webapps/
```

The general structure of a CellBase web service call is:

`servername/cellbase/webservices/rest/{version}/{species}/{category}/{subcategory}/id/{resource}?{filters}`

Detailed documentation on CellBase web services can be found at:

[[http://wiki.opencb.org/projects/cloud/doku.php?id=cellbase:user-manual]]

For example:

  - Get information of Human genes located in Chromosome 3 between coordinates 55 and 100000; execute

`curl http://www.ebi.ac.uk/cellbase/webservices/rest/v3/hsapiens/genomic/region/3:55-100000/gene`

  - Get data for Mus Musculus BRCA2:

`curl http://www.ebi.ac.uk/cellbase/webservices/rest/v3/mmusculus/feature/gene/BRCA2/info` 

  - Get all Human variants associated with beta-Thalassemia:

`curl http://www.ebi.ac.uk/cellbase/webservices/rest/v3/hsapiens/genomic/variant/beta_Thalassemia/phenotype`

  - Get information for all Drosophila Melanogaster chromosomes:

`curl http://wwwdev.ebi.ac.uk/cellbase/webservices/rest/v3/dmelanogaster/genomic/chromosome/all`

##### Using Python

```python
#!/usr/bin/python

import urllib2
import json
import zlib

url = 'http://wwwdev.ebi.ac.uk/cellbase/webservices/rest/v3/hsapiens/genomic/region/3:1166666-1166667/gene'
req = urllib2.Request(url)
req.add_header("Accept-Encoding", "gzip")

response = urllib2.urlopen(req)
json_data = response.read()

data = zlib.decompress(json_data, 16+zlib.MAX_WBITS)
data = json.loads(data)

print data
```

##### Using Java Client
