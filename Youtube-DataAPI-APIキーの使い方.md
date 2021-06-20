Dockerのバックエンド内で動くこと確認してます。

## 必要なライブラリ
（後でDockerfileに追記した方が良さそう）

```
$ pip install oauth2client google-api-python-client
```

## サンプルコード

引数で指定したワードに対して、1週間以内の動画25件の情報(タイトル, ビデオのリンク, サムネイル画像のリンク)を標準出力に表示するコートです。
(地域は日本, コンテンツは不適切動画を除く)

実行例
```
$ python sample_search.py --q 大谷翔平
```

![](https://user-images.githubusercontent.com/34850155/122664021-ac138180-d1d9-11eb-898b-d50eb72f333a.png)

ソースコード
sample-search.py
```python
from datetime import datetime, timedelta
from apiclient.discovery import build
from apiclient.errors import HttpError
from oauth2client.tools import argparser

# Set DEVELOPER_KEY to the API key value from the APIs & auth > Registered apps
# tab of
#   https://cloud.google.com/console
# Please ensure that you have enabled the YouTube Data API for your project.
DEVELOPER_KEY = "YOUR_YOUTUBE_API_KEY"
YOUTUBE_API_SERVICE_NAME = "youtube"
YOUTUBE_API_VERSION = "v3"

def youtube_search(options):
  youtube = build(YOUTUBE_API_SERVICE_NAME, YOUTUBE_API_VERSION,
    developerKey=DEVELOPER_KEY)

  # Call the search.list method to retrieve results matching the specified
  # query term.
  one_week_ago = (datetime.today() - timedelta(days=7))
  one_week_ago_iso = one_week_ago.isoformat("T") + "Z"

  search_response = youtube.search().list(
    q=options.q,
    part="id,snippet",
    maxResults=options.max_results,
    type="video",
    publishedAfter=one_week_ago_iso,
    safeSearch="strict",
    regionCode="JP"
  ).execute()

  videos = []

  # Add each result to the appropriate list, and then display the lists of
  # matching videos, channels, and playlists.
  for search_result in search_response.get("items", []):
    if search_result["id"]["kind"] == "youtube#video":
        videos.append("title: %s, videoUrl: https://www.youtube.com/watch?v=%s thumbnailsUrl: %s" 
                % (search_result["snippet"]["title"], search_result["id"]["videoId"], search_result["snippet"]["thumbnails"]["high"]["url"]))

  print("Videos:\n", "\n".join(videos), "\n")

if __name__ == "__main__":
  argparser.add_argument("--q", help="Search term", default="Google")
  argparser.add_argument("--max-results", help="Max results", default=25)
  args = argparser.parse_args()

  try:
    youtube_search(args)
  except Exception as e:
      print(e)
```