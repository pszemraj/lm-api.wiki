
# API call structure 


This repo currently uses the "engines" API for calling models. Engines has the following structure:

```python
    engines: {
      "data": [
        {
          "created": null,
          "id": "davinci-instruct-beta",
          "object": "engine",
          "owner": "openai",
          "permissions": null,
          "ready": true
        },
        ...
        ]
        // some stuff that doesn't matter
    }

```

We access it via `engines["data"][I]`

---

We plan to switch to the "models" API eventually as that is the newer one