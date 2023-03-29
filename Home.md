Welcome to the python-boss wiki!
 <!DOCTYPE html>
 <html>
 <body>

 <h1>Members</h1>
  
 <ul>
  {% for x in mymembers %}
    <li>{{ x.firstname }} {{ x.lastname }}</li>
  {% endfor %}
 </ul>

 </body>
 </html>