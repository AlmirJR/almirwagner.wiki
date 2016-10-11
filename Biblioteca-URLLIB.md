>>> import urllib<br>
>>> url = 'http://diveintomark.org/projects/feed_parser/feedparser.py'<br>
>>> arq = urllib.urlopen(url)<br>
>>> open(‘feedparser.py’, ‘w’).write(arq.read())<br>
>>> import feedparser<br>
>>> terra = feedparser.parse('http://rss.terra.com.br/0,,EI1,00.xml')<br>
>>> terra.values()<br>
[...]<br>