## APIキーの取得
ここのサイトのGet APIキーを押して進めてください。
https://newsapi.org/

## サンプルコード

```
$ python searc.py --q 大谷翔平
```

```python
import requests
import sys
from oauth2client.tools import argparser

API_KEY = YOUR_NEWS_API_KEY

def news_search(options):
    url = 'https://newsapi.org/v2/everything?q={}&apiKey={}&sortBy=popularity'.format(options.q, API_KEY)
    response = requests.get(url)
    response = response.json()
    print(response)

if __name__ == "__main__":
    argparser.add_argument("--q", help="Search term", default="Google")
    args = argparser.parse_args()
```