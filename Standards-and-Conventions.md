# Building Your App

Here is the standard breakdown of what your file should likely look like

---
```python
# import Render Engine components
# import render_engine built-in parsers
# import render engine plugins and themes
from render_engine import Site, Page, Collection
from render_engine.parsers.markdown import MarkdownPageParser
from render_engine_kjaymiller_theme import kjaymiller
from render_engine_youtube_embed import YouTubeEmbed

# create Site() as `app` or `site`
# add your `output_path` (if not default)
# add local `static_paths`
# register plugins and themes

app = Site()
app.output_path = "output"
app.static_paths.add("static")
app.register_plugins(YouTubeEmbed)
app.register_theme(kjaymiller)

# add any custom settings
settings = {
   "SITE_TITLE": "My Cool Website",
   "SITE_URL": "http://example.com",
   "plugins": "YouTubeEmbed": {...},
   "theme": {...},
}
app.site_vars.update()

# Add Routes. Start with single pages and add Collections
@app.page
class Index(Page):
    ...

@app.collection
class Pages(Collection):
    ...
```

---

## Site_Vars

### Best Practices

#### PREFER UPDATE OVER OVERWRITING

When you provide your own settings, it's best to update instead of overwriting.

**INSTEAD OF**

```python
site = Site()
settings = {
    "SITE_TITLE": "My Cool Site"
}
site.site_vars = settings
```

**DO THIS**

```python
site = Site()
settings = {
    "SITE_TITLE": "My Cool Site"
}
site.site_vars.update(settings)
```

Default site_vars

```python
site_vars: dict = {
    "SITE_TITLE": "Untitled Site",
    "SITE_URL": "http://localhost:8000/",
    "DATETIME_FORMAT": "%d %b %Y %H:%M %Z"
}
```