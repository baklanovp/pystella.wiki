To use the pystella you have 3 options:
- run scripts from pystella's dir. Ex: >: ubv.py -h
- run pystella envelope from pystella's dir. Ex: >> pystella.py
- ipython way. 
   - import pystella as ps 
   - mdl = ps.Stella('modelname')
   - curves = mdl.curves(['U','B','V'])