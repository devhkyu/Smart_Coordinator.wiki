# Server
This is how to setting python flask server.

### Download   
Download python at <http://www.python.org/downloads> 

### Install python flask   
1. Upgrade python `pip install --upgrade pip`
![upgrade python](https://user-images.githubusercontent.com/44634594/85227270-692c9b80-b417-11ea-8161-efe1607fd794.PNG)   

1. Install python flask `pip install flask`
![install flask](https://user-images.githubusercontent.com/44634594/85227344-d2acaa00-b417-11ea-8168-ab0f78c9be21.PNG)   

### Sample Code
```
import flask
import werkzeug
from flask import Flask, render_template
from flask_caching import Cache
from flask import make_response

app = flask.Flask(__name__)
app.config["CACHE_TYPE"] = "null"

cache = Cache()

@app.route('/', methods=['GET', 'POST'])
def handle_request():
    imagefile = flask.request.files['image']
    filename = werkzeug.utils.secure_filename(imagefile.filename)
    print("\nReceived image File name : " + imagefile.filename)
    imagefile.save("static/img/"+ imagefile.filename)
    return "image return"

@app.route('/imgToHtml')
def image_to_html():
    return render_template('img.html', image_file="img/androidFlask.jpg")
    

if __name__ == '__main__':
    app.run(host="0.0.0.0", port=7001, debug=True)
```   

<hr>

# Application
This is application part
