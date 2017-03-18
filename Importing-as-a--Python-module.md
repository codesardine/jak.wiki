Create a file myapp.py drop in the code below.

 Jade application kit will look for all needed additional files in the directory were myapp.py resides. 

Example:
```
#!/usr/bin/python
try:
    from j import AK
    
except Exception as err:
    print("Ops something went wrong: " + str(err))
    
AK.Api.html = """
<h1>jade Application Kit rocks</h1>
<p>hey my app is great<p>
"""  
AK.Api.javascript = """
alert('inject javascript');
"""
AK.run()
```