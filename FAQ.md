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
