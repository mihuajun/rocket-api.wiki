语法为标准的mongodb command语法，见： https://docs.mongodb.com/manual/reference/command/ 
```
str = """
{
  "insert":"book",
  "documents":[
    {
      "name":"富贵",
      "price":38.8
    }]
}
"""
return db.insert(str)
```