# No element is fetched. I'm looking for an image.
If your configuration looks like that:
```
"type": "xpath",
"xpath": "p[@class ='e']//img"
```
Change it to 
```
"type": "xpath",
"xpath": "p[@class ='e']//img/.."
```
*Why does it work?* Feediron takes the innerhtml. There is no html within the image tag. by ```/..``` You go up one element.

# Images not showing correctly

This can be caused by a number of issues.

1. Images are loaded with javascript

Visit the site in you browser with javascript disabled. If the images fail to show it means they are loaded via script. Unfortunately at this time there is nothing Feediron can do to fix this issue.

2. Images contain the [srcset attribute](https://www.w3schools.com/tags/att_source_srcset.asp)

srcset can break images in your rrs feed, sometimes simply replacing srcset with null can fix your issue.

```json
    "modify": [
        {
            "type": "replace",
            "search": [
                "srcset"
            ],
            "replace": [
                "null"
            ]
        }
    ]
```