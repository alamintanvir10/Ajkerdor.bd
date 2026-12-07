import re, json, html, urllib.request
from datetime import datetime, timezone, timedelta

BN = str.maketrans("০১২৩৪৫৬৭৮৯", "0123456789")
U1 = "https://market.dam.gov.bd/market_daily_price_report"
U2 = "https://market.dam.gov.bd/retail_price_commodity_report/print"

def get(url):
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(req, timeout=60) as r:
        return r.read().decode("utf-8", "replace")

def rng(text):
    nums = re.findall(r"\d+(?:\.\d+)?", text.translate(BN).replace(",", ""))
    if not nums:
        return None
    lo = float(nums[0])
    hi = float(nums[1]) if len(nums) > 1 else lo
    return lo, hi

def parse_stockbox(page):
    out = {}
    for name, val in re.findall(r'<a href="#[^"]*">([^<]+)</a>:(?:&nbsp;|\s)*([^<]+)', page):
        r = rng(val)
        if r:
            out.setdefault(html.unescape(name).strip(), r)
    return out

def parse_table(page):
    out = {}
    for tr in re.findall(r"<tr[^>]*>(.*?)</tr>", page, re.S):
        cells = [re.sub(r"\s+", " ", html.unescape(re.sub(r"<[^>]+>", " ", c))).strip()
                 for c in re.findall(r"<t[dh][^>]*>(.*?)</t[dh]>", tr, re.S)]
        if len(cells) >= 3 and re.fullmatch(r"\d+", cells[0].translate(BN)):
            r = rng(cells[2])
            if r:
                out.setdefault(cells[1], r)
    return out

CHICKEN = re.compile(r"মুরগ|ব্রয়লার|সোনালী|broiler|chicken|\bhen\b|sonali", re.I)
FISH = re.compile(r"মাছ|ইলিশ|রুই|কাতলা|তেলাপিয়া|পাঙ্গাস|পাঙাস|চিংড়ি|কই|শিং|মাগুর|পাবদা|বোয়াল|পুঁটি|fish|hilsa|rohu|catla|tilapia|pangas|prawn|shrimp", re.I)

items, errors, report_date = {}, [], None
for url, fn in [(U1, parse_stockbox), (U2, parse_table)]:
    try:
        page = get(url)
        for k, v in fn(page).items():
            items.setdefault(k, v)
        if fn is parse_table:
            text = re.sub(r"<[^>]+>", " ", page)
            m = re.search(r"Report Date:\s*([0-9]{1,2} [A-Za-z]+,? [0-9]{4})", text)
            if m:
                report_date = m.group(1)
    except Exception as e:
        errors.append(url + ": " + str(e))

if not items:
    raise SystemExit("No prices found: " + "; ".join(errors))

def pick(rx):
    return [{"name": k, "low": v[0], "high": v[1]} for k, v in items.items() if rx.search(k)]

now = datetime.now(timezone(timedelta(hours=6)))
data = {
    "checked_at": now.strftime("%Y-%m-%d %H:%M"),
    "report_date": report_date,
    "chicken": pick(CHICKEN),
    "fish": pick(FISH),
    "seen": sorted(items),
    "errors": errors,
}
with open("prices.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=1)
print("ok", len(items), "items;", len(data["chicken"]), "chicken;", len(data["fish"]), "fish")
