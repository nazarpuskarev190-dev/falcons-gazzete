"""Бесплатная автоматизация: новости берём из RSS (Bing News), текст переписывает Gemini (бесплатный ключ)."""
import json, os, re, html, hashlib, datetime, urllib.request, urllib.parse
import xml.etree.ElementTree as ET
from email.utils import parsedate_to_datetime

KEY = os.environ["GEMINI_API_KEY"]
MODEL = os.environ.get("GEMINI_MODEL", "gemini-flash-latest")  # при ошибке 404/429 смените модель в AI Studio
QUERIES = ["Team Falcons CS2", "NiKo CS2", "m0NESY", "Falcons karrigan kyousuke"]
NAMES = ("falcons", "niko", "m0nesy", "teses", "kyousuke", "karrigan", "zonic")
UA = {"User-Agent": "Mozilla/5.0 (compatible; FalconsGazette/1.0)"}
MAX_AGE_H, TRIES, MAX = 36, 2, 60

def get(url):
    return urllib.request.urlopen(urllib.request.Request(url, headers=UA), timeout=25).read()

def candidates():
    out = {}
    now = datetime.datetime.now(datetime.timezone.utc)
    for q in QUERIES:
        try:
            root = ET.fromstring(get("https://www.bing.com/news/search?format=rss&q=" + urllib.parse.quote(q)))
        except Exception as e:
            print("RSS не открылся:", q, e); continue
        for it in root.iter("item"):
            title = html.unescape(it.findtext("title") or "")
            link = it.findtext("link") or ""
            real = urllib.parse.parse_qs(urllib.parse.urlparse(link).query).get("url", [link])[0]
            try:
                dt = parsedate_to_datetime(it.findtext("pubDate"))
            except Exception:
                continue
            if (now - dt).total_seconds() / 3600 > MAX_AGE_H:
                continue
            if any(n in title.lower() for n in NAMES):
                out[real] = (dt, title, real)
    return sorted(out.values(), key=lambda x: x[0], reverse=True)

def page_text(url):
    raw = get(url).decode("utf-8", "ignore")
    raw = re.sub(r"(?is)<(script|style|noscript|nav|footer|header|aside)[^>]*>.*?</\1>", "", raw)
    ps = [html.unescape(re.sub(r"<[^>]+>", "", p)).strip() for p in re.findall(r"(?is)<p[^>]*>(.*?)</p>", raw)]
    return "\n".join(p for p in ps if len(p) > 60)[:7000]

def gemini(prompt):
    body = json.dumps({"contents": [{"parts": [{"text": prompt}]}],
                       "generationConfig": {"responseMimeType": "application/json", "temperature": 0.4}}).encode()
    req = urllib.request.Request(
        f"https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent", data=body,
        headers={"Content-Type": "application/json", "x-goog-api-key": KEY})
    r = json.load(urllib.request.urlopen(req, timeout=90))
    return json.loads(r["candidates"][0]["content"]["parts"][0]["text"])

arts = json.load(open("articles.json", encoding="utf-8"))
seen = set(json.load(open("seen.json", encoding="utf-8"))) if os.path.exists("seen.json") else set()
seen |= {u for a in arts for _, u in a["src"]}
recent = [a["title"] for a in sorted(arts, key=lambda a: a["date"], reverse=True)[:15]]
added = 0

for dt, title, url in [c for c in candidates() if c[2] not in seen][:TRIES]:
    try:
        text = page_text(url)
    except Exception as e:
        print("не скачалась:", url, e); seen.add(url); continue
    if len(text) < 800:
        seen.add(url); continue
    prompt = f"""Ты редактор русскоязычной газеты о команде Team Falcons по CS2. Вот текст новости-источника:
---
{text}
---
Уже опубликованные заголовки: {recent}
Если это та же новость, что одна из опубликованных, верни {{"duplicate": true}}.
Иначе напиши ОРИГИНАЛЬНУЮ статью на русском СВОИМИ СЛОВАМИ: не копируй предложения источника, цитаты не длиннее 10 слов, используй только факты из текста, ничего не выдумывай. Слухи помечай как слухи.
Верни JSON: {{"duplicate": false, "title": "...", "dek": "одно предложение", "tags": ["Falcons", "...игроки/турнир/Трансферы"], "body": ["абзац 1", "абзац 2", "абзац 3"]}}"""
    try:
        res = gemini(prompt)
    except Exception as e:
        print("Gemini ошибка:", e); break
    seen.add(url)
    if res.get("duplicate") or not res.get("body") or not res.get("title"):
        continue
    domain = urllib.parse.urlparse(url).netloc.replace("www.", "")
    tags = [str(t) for t in res.get("tags", [])][:6]
    if "Falcons" not in tags:
        tags.insert(0, "Falcons")
    arts.append({"id": dt.strftime("%Y%m%d") + "-" + hashlib.md5(url.encode()).hexdigest()[:6],
                 "date": dt.date().isoformat(), "tags": tags, "title": res["title"],
                 "dek": res.get("dek", ""), "body": [str(p) for p in res["body"]], "src": [[domain, url]]})
    added += 1
    break

arts = sorted(arts, key=lambda a: a["date"], reverse=True)[:MAX]
json.dump(arts, open("articles.json", "w", encoding="utf-8"), ensure_ascii=False, indent=1)
json.dump(sorted(seen)[-500:], open("seen.json", "w", encoding="utf-8"), indent=1)

d = datetime.date.today()
months = "января февраля марта апреля мая июня июля августа сентября октября ноября декабря".split()
page = open("template.html", encoding="utf-8").read()
page = page.replace("__ARTICLES__", json.dumps(arts, ensure_ascii=False).replace("<", "\\u003c"))
page = page.replace("14 декабря 2026", f"{d.day} {months[d.month-1]} {d.year}")
open("docs/index.html", "w", encoding="utf-8").write(page)
print("добавлено статей:", added)
