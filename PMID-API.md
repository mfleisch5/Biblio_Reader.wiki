* use '+'s for whitespace instead of ' ' or '%20'

REST URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?`

k:v pairs:
* db:pubmed
* term:[title]
* retmax:1
* field:title

***

optional:
* retmode:[json | xml] (default: xml)
* author: [author]
* year: [year]

etc.

examples:
* [`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title`](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title)
* [`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json`](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json)
* [`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json&year=2011`](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json&year=2011)
* [`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json&year=2011&author=yeo`](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=the+organization+of+the+human+cerebral+cortex+estimated+by+intrinsic+functional+connectivity&retmax=1&field=title&retmode=json&year=2011&author=yeo)