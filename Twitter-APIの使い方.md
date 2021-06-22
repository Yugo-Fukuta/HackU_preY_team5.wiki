
# APIv1.1
## 概要
search APIを使います。
ドキュメント: https://developer.twitter.com/en/docs/twitter-api/v1/tweets/search/api-reference/get-search-tweets
result_typeで"popular"に指定すると人気ツイートを取得できます。

## サンプルコード

サードパーティが非常に優秀です。
必要なライブラリ

```
$ pip install twitter
```

**トップツイートの検索**

```python
from twitter import *                                                           

t = Twitter(auth=OAuth(TOKEN, TOKEN_SECRET, CONSUMER_KEY, CONSUMER_SECRET))
data = t.search.tweets(q="大谷翔平", lang="ja", result_type="popular")
print(data)
```

レスポンス例:
https://drive.google.com/file/d/1zuiWIr_359H1j4swc5UmS7jFrEHPr7-6/view?usp=sharing

# APIv2(多分使わなさそうです)
## 概要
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