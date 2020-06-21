# Server
This is how to set python flask server.

### Download   
![python](https://img.shields.io/badge/Python-3.7.3%2B-green.svg)   
Download python at <http://www.python.org/downloads> 

### Install python flask   
1. Upgrade python `pip install --upgrade pip`
![upgrade python](https://user-images.githubusercontent.com/44634594/85227270-692c9b80-b417-11ea-8161-efe1607fd794.PNG)   

1. Install python flask `pip install flask`
![install flask](https://user-images.githubusercontent.com/44634594/85227344-d2acaa00-b417-11ea-8168-ab0f78c9be21.PNG)   

## Sample Code

* Receive image from App
```ruby
def handle_request():
    imagefile = flask.request.files['image']
    filename = werkzeug.utils.secure_filename(imagefile.filename)
    print("\nReceived image File name : " + imagefile.filename)
    imagefile.save("static/img/"+ imagefile.filename)
    return "image received"
```   
* Send image to App
```ruby
@app.route('/imgToHtml')
def image_to_html():
    return render_template('img.html',image_file="img/androidFlask.jpg")
```   

<hr>

# Application
This is smart coordinator application.

## Main Layout
![main layout](https://user-images.githubusercontent.com/44634594/85227894-10f79880-b41b-11ea-8417-0600479d502f.PNG)
* Start Screen   
Moving GIF image used [Glide](https://github.com/bumptech/glide)
* Closet Scren   
If you click light button in closet screen, change to closet layout.

## Closet Layout
![closet layout](https://user-images.githubusercontent.com/44634594/85227897-17861000-b41b-11ea-97af-b83bbe830eae.PNG)
* If you click camera or album button, you can upload image.   
**Masked images** appear in the application.   
* If clothes are clicked, recommend clothes that match them.

## Calendar / Weather Layout
![calendar, weather layout](https://user-images.githubusercontent.com/44634594/85227902-1ce35a80-b41b-11ea-8f6e-9d80a6a8ee1b.PNG)
* Calendar layout   
You can save and check your schedule.   
Used [material calendar view](https://github.com/prolificinteractive/material-calendarview)
* Weather layout   
Based on the current location, the weather appears every three hours.   
Used [openWeatherMap API](https://openweathermap.org/api/one-call-api?gclid=Cj0KCQjwirz3BRD_ARIsAImf7LMiCxhiM6RSuod60nLhoSIREYY1B9IiQVmqLGJ76KcMcwyvSoQeOFMaAkM3EALw_wcB)

# License
```
Copyright 2020 jungyg1228 (YouJi Jeong)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```