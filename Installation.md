# Installation
![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)
![pycharm](https://img.shields.io/badge/Pycharm-2019.2%2B-blue.svg)
![python](https://img.shields.io/badge/Python-3.7.3%2B-green.svg)
![tensorflow](https://img.shields.io/badge/Tensorflow-1.14.0%2B-green.svg)
![keras](https://img.shields.io/badge/Keras-2.3.0%2B-green.svg)
![konlpy](https://img.shields.io/badge/Konlpy-0.5.1%2B-green.svg)

If you want to run this code, you should install below ```python modules```.
```
pip install tensorflow==1.14.0
pip install keras==2.2.5
pip install "numpy<1.17"
pip install pillow, cv2
```

<h3>Source Files</h3>

<h4><a href="https://www.kaggle.com/c/imaterialist-fashion-2019-FGVC6/data">iMaterialist Fashion 2019 at FGVC6</a></h4>

```
train.csv   // Labeled training images
train.zip   // Training image set
test.zip   // Testing image set
label_description.json   // Metadata for image label
```

<h4>Crawled images (We cannot provide this)</h4>

```
Camscon (https://camscon.kr/)
FashionGio (http://www.fashiongio.com/)
Sn@pp (http://zine.istyle24.com/)
Musinsa (https://www.musinsa.com/)
Instagram (http://instagram.com/)
Google Image Search (http://google.com/)
```

<h4><a href="https://github.com/matterport/Mask_RCNN">Mask RCNN</a></h4>

```
You should fix code at Mask_RCNN/mrcnn/model.py line 2191:
```
```ruby
  # Add metrics for losses
  for name in loss_names:
      self.keras_model.metrics_tensors = []   # You should add this code
      if name in self.keras_model.metrics_names:
          continue
```
<hr>
