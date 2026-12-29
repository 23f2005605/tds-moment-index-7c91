---
name: tds-moment-finder-7c91
description: Find timestamped TDS lecture links for a student question using indexed English captions.
---

# Find a TDS lecture moment

Use the student's exact question. Fetch the caption search index and rank 90-second windows. Run the commands below, replacing QUESTION with the question using safe shell quoting. Return only the resulting JSON.

~~~bash
curl -fsSL --retry 2 https://raw.githubusercontent.com/23f2005605/tds-moment-index-7c91/main/index.json.gz -o /tmp/tds-index-7c91.gz
python3 - 'QUESTION' <<'PY'
import json,gzip,sys,re,math,collections
q=sys.argv[1]
with gzip.open('/tmp/tds-index-7c91.gz','rt',encoding='utf8') as f: data=json.load(f)
stop=set('a an the and or of in on at to for from with is are was were be been being it its this that these those i you we they he she your our their as by if then so than not can will would should could may might do does did have has had what which who how where when why into out up down about over under also just like some any all more most very now here there one two three going get got use using used make want know see look let well right okay yeah actually really thing things way kind sort say said first next last time video course td s'.split())
def stem(w):
    w=w.lower()
    if len(w)>5 and w.endswith('ies'): return w[:-3]+'y'
    if len(w)>5 and w.endswith('ing'): return w[:-3]
    if len(w)>4 and w.endswith('s') and not w.endswith('ss'): return w[:-1]
    return w
def words(t): return {stem(w) for w in re.findall('[a-zA-Z][a-zA-Z0-9]{2,}',t.lower()) if w not in stop}
terms=words(q)
aliases=[('gcp','google cloud'),('deploy','deployment hosting host'),('postgres','postgresql'),('k8s','kubernetes'),('llm','large language model'),('embedding','embeddings vector'),('rag','retrieval augmented generation')]
for a,b in aliases:
    if stem(a) in terms or a in q.lower(): terms.update(words(b))
scores=collections.defaultdict(float)
N=len(data['docs'])
for term in terms:
    hits=data['postings'].get(term,[])
    if not hits: continue
    idf=math.log(1+(N-len(hits)+.5)/(len(hits)+.5))
    for d,tf in hits: scores[d]+=idf*tf/(tf+1.4)
links=[]; used=set()
for d,_ in sorted(scores.items(),key=lambda x:x[1],reverse=True):
    vid,sec=data['docs'][d]
    if vid in used: continue
    used.add(vid)
    links.append(f'https://www.youtube.com/watch?v={vid}&t={max(0,sec+25)}s')
    if len(links)==5: break
print(json.dumps({'question':q,'links':links}))
PY
~~~

The first link is the strongest caption match. Other links provide alternative lectures. Keep timestamps and JSON format. The index uses public TDS-linked English captions and stores word counts, not full transcripts.
