# Server
This is how to setting python flask server.

### Download   
Download python at <http://www.python.org/downloads> 

### Install python flask   
1. Upgrade python `pip install --upgrade pip`
![upgrade python](https://user-images.githubusercontent.com/44634594/85227270-692c9b80-b417-11ea-8161-efe1607fd794.PNG)   

1. Install python flask `pip install flask`
![install flask](https://user-images.githubusercontent.com/44634594/85227344-d2acaa00-b417-11ea-8168-ab0f78c9be21.PNG)   

## Sample Code

* Receive image from App
```
def handle_request():
    imagefile = flask.request.files['image']
    filename = werkzeug.utils.secure_filename(imagefile.filename)
    print("\nReceived image File name : " + imagefile.filename)
    imagefile.save("static/img/"+ imagefile.filename)
    return "image received"
```   
* Send image to App
```
@app.route('/imgToHtml')
def image_to_html():
    return render_template('img.html',image_file="img/androidFlask.jpg")
```   

<hr>

# Application
This is smart coordinator application.

## Main Layout
![main layout](https://user-images.githubusercontent.com/44634594/85227894-10f79880-b41b-11ea-8417-0600479d502f.PNG)
If you click light button in closet screen, change to closet layout.

## Closet Layout
![closet layout](https://user-images.githubusercontent.com/44634594/85227897-17861000-b41b-11ea-97af-b83bbe830eae.PNG)
* If you click camera button, you can take a picture.
* If you click album button, you can upload image.

## Calendar / Weather Layout
![calendar, weather layout](https://user-images.githubusercontent.com/44634594/85227902-1ce35a80-b41b-11ea-8f6e-9d80a6a8ee1b.PNG)