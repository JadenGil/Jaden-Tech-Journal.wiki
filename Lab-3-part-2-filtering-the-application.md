Edit the form in button.html and add the following code:

![image](https://github.com/user-attachments/assets/ef28ef50-b8fe-495f-b88b-1be5c2865d42)

Then in app.py add the circled lines to the code:

![image](https://github.com/user-attachments/assets/d9594a70-91f9-4748-8512-282cece4dd88)

Now when you enter a name and email on the website it will take you to this page:

![image](https://github.com/user-attachments/assets/b73a2eca-e42f-4e0d-ba01-a9c931598f6d)

***

Deliverable 1:

![image](https://github.com/user-attachments/assets/d3b545dd-73a2-40c4-8fea-6415ee978582)

Deliverable 2:

![image](https://github.com/user-attachments/assets/0de8bf34-524e-46ed-94ac-335ef60299a1)

The highlighted code shows how I made it so it'll only accept inputs from a calendar:

![image](https://github.com/user-attachments/assets/fe9b3395-d48b-44de-8340-05e54bd6963f)

Deliverable 3:

The website successfully saved the Owner and pets name and birth. And it is tied to the owner ID:

![image](https://github.com/user-attachments/assets/9ca08558-0456-44c1-b8a5-d96adfdcff59)

***

Pets app.py code:

```
app = Flask(__name__)

db = pymysql.connect(host='192.168.1.10', user='webserver2', database='pets', password='mypass')

@app.route("/test_database", methods=["POST"])
def test_database():
  cursor = db.cursor()
  sql = "SELECT * FROM pets"
  cursor.execute(sql)
  results = cursor.fetchall()
  for item in results:
    print(item)
  return "ok"

@app.route("/form_submitted", methods=["POST"])
def form_submitted():
  owner_name = request.form['owner_name']
  cat_name = request.form['cat_name']
  cat_birth = request.form['cat_birth']

  cursor2 = db.cursor()
  sql = "INSERT INTO owner (name) VALUES (%s)"
  cursor2.execute(sql, (owner_name))
  db.commit()
  cursor2.close()
 
  cursor3 = db.cursor()
  sql = "INSERT INTO cats (name, birth) VALUES (%s, %s)"
  cursor3.execute(sql, (cat_name, cat_birth))
  db.commit()
  cursor3.close()
  return "Form Submitted"

@app.route("/", methods=["GET"])
def home():
  return render_template("pets.html", title="pets", name="Jaden")
```
