Create a file myapp.py drop in the code below.

 Jade application kit will look for all needed adicional files in the directory were myapp.py resides. 

Example:
```
#!/usr/bin/python
try:
    from j import AK
    
except Exception as err:
    print("Ops something went wrong: " + str(err))
    
# 
# your code here do some stuff.
#   
AK.run()
```