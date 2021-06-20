## 必要なライブラリ
```
$ pip install requests
```

## 使用するAPI
Recent searchという最新のツイートをリストで取得するAPIを使います。
かなりクエリパラメーターが多様なので、どれを指定するか検討が必要かと思います。

APIリファレンス: https://developer.twitter.com/en/docs/twitter-api/tweets/search/api-reference/get-tweets-search-recent

１つのトークンで15分あたり180リクエストが限界だそうです。

## サンプルコード

指定されたキーワードで最新のツイート25件のURL, テキストを標準出力に表示します。
広告(大谷選手だったらザバスのキャンペーン)やRTしてるだけのようなツイートまで取得されてしまうのが悩み

実行例
```
$ python get_latest_tweet.py --q 大谷翔平
```

get_latest_tweet.py
```python
import requests
import json
from oauth2client.tools import argparser

TWITTER_BEARER_TOKEN = "YOUR_TWITTER_BEARER_TOKEN"
search_url = "https://api.twitter.com/2/tweets/search/recent"

def twitter_search(options):
    query_params = {'query': options.q,'tweet.fields': 'author_id', "max_results": options.max_results}
    headers = {"Authorization": "Bearer {}".format(TWITTER_BEARER_TOKEN)}

    response = requests.request("GET", search_url, headers=headers, params=query_params)
    if response.status_code != 200:
        raise Exception(response.status_code, response.text)

    response = response.json()
    tweets = response["data"]
    for tweet in tweets:
        print("tweetUrl: https://twitter.com/twitter/status/%s, text: %s" % (tweet["id"], tweet["text"]))

if __name__ == "__main__":
    argparser.add_argument("--q", help="Search term", default="Google")
    argparser.add_argument("--max-results", help="Max results", default=20)
    args = argparser.parse_args()
    twitter_search(args)
```