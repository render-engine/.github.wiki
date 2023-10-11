# Page Build Pattern
---
```markdown
# imports
# create Site()
# add your output_path and static
# register plugins and themes
# add any custom settings
# add routes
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