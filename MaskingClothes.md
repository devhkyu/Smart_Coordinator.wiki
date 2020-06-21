# <a href="https://github.com/ChoiHyungKyu/MaskingClothes">MaskingClothes</a>
`MaskingClothes` is an `OpenAPI` that masks images and classifies upper, lower, whole items using Mask-RCNN(matterport).

Data Flow
------------
![dataflow](https://user-images.githubusercontent.com/44195740/85226796-55cc0100-b414-11ea-9347-a20c48737b60.png)

Installation
----------------
![python](https://img.shields.io/badge/Python-3.7.3%2B-blue.svg)
![tensorflow](https://img.shields.io/badge/Tensorflow-1.14.0%2B-blue.svg)
![keras](https://img.shields.io/badge/Keras-2.3.0%2B-blue.svg)

If you want to run this code, you should install `below modules`.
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

Mask RCNN(Training)
-------------------
![maskrcnn](https://user-images.githubusercontent.com/44195740/85226795-54023d80-b414-11ea-9dc9-c21d0414fcf1.png)

<h3>Construct Mask RCNN Model</h3>

```ruby
model.train([train_dataset], [valid_dataset], [learning_rate], [epochs], [layers], [augmentation])
```

```ruby
start = time.time()
model.train(train_dataset, valid_dataset,
            learning_rate=LR*2,
            epochs=EPOCHS[0],
            layers='heads',
            augmentation=None)

history = model.keras_model.history.history
end = time.time()
print('Duration:', end-start, 'seconds\n')
```

<hr>

Detailer(CNN)
----------------
![detailer](https://user-images.githubusercontent.com/44195740/85226797-56fd2e00-b414-11ea-9901-5e99f6a4f088.png)

<h3>Categories</h3>

```ruby
# Set Categories
categories = ["원피스", "블라우스", "코트", "롱자켓", "패딩", "티셔츠", "맨투맨", "니트", "자켓", "가디건",
              "점퍼", "뷔스티", "스웨터", "남방", "스커트", "슬랙스", "린넨팬츠", "데님팬츠"]
num_cat = len(categories)
```

<h3>Construct CNN Model</h3>

```ruby
# Construct CNN Model
model = Sequential()
model.add(Conv2D(32, (3, 3), input_shape=train_X.shape[1:], padding='same'))
model.add(Activation('relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Dropout(0.25))
model.add(Conv2D(64, (3, 3), padding='same'))
model.add(Activation('relu'))
model.add(Conv2D(64, (3, 3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512))
model.add(Activation('relu'))
model.add(Dropout(0.5))
model.add(Dense(num_cat))
model.add(Activation('softmax'))
model.compile(loss='binary_crossentropy', optimizer='rmsprop', metrics=['accuracy'])
```

<hr>

How to use
--------------
If you just want to mask image, import <a href="https://github.com/ChoiHyungKyu/MaskingClothes">MaskingClothes</a>.


<h3>Source Files</h3>

```
MaskingClothes/Source/label_descriptions.json   // Fashion Category
MaskingClothes/Source/mask_rcnn_fashion_0006.h5   // Weight File (Smart_Coordinator)
```
You can download source files(226.8Mb) at `http://naver.me/xLvqecht` <br>
If you can't download, please contact `fab@kakao.com` `(Hyungkyu Choi)`

<h3>Param & Return Values</h3>

```ruby
def __init__(self, img_size=None, threshold=None, gpu_count=None, images_per_gpu=None):
    ...
    
    - img_size(default: 512)
    - threshold(default: 0.7)
    - gpu_count(default: 1)
    - images_per_gpu(default: 1)
```
```ruby
def run(self, IMG_DIR):
    ...
    return img, masked_image, label_type, label, score, complete
    
    - IMG_DIR = directory of image (ex: Images/mask1.jpg)
    - img = Original image (Image)
    - masked_image = Result Image (list of Image)
    - label_type = Upper, Lower, Whole (list)
    - label = Specific category name (list)
    - complete = Whether model detects items well
```

<h3>Example code</h3>

<h4>Example 1: Masking complete sets</h4>

```ruby
import mask_clothes
model = mask_clothes.Model(img_size=512, threshold=0.7, gpu_count=1, images_per_gpu=1)
ROOT_DIR = 'Result/'

for x in range(1, 20):
    img, masked_image, label_type, label, score, complete = model.run(IMG_DIR='Images/mask' + str(x) + '.jpg')
    if complete is True:
        for y in range(len(label)):
            directory = ROOT_DIR + label_type[y] + '/' + str(x) + '_' + label[y] + '.jpeg'
            masked_image[y].save(directory)
```

![ex1](https://user-images.githubusercontent.com/44195740/82737650-7cdbd800-9d6d-11ea-935c-f0a10b9737c6.png)

<h4>Example 2: Displaying masked images</h4>

```ruby
import mask_clothes
model = mask_clothes.Model(img_size=512, threshold=0.7, gpu_count=1, images_per_gpu=1)

img, masked_image, label_type, label, score, complete = model.run(IMG_DIR='Images/mask1.jpg')
for x in masked_image:
    x.show()
```

![ex2](https://user-images.githubusercontent.com/44195740/82737653-85cca980-9d6d-11ea-9338-a73fa027d621.png)

<hr>

Evaluation
------------
<h3>Mask RCNN(1)</h3>

![1](https://user-images.githubusercontent.com/44195740/85227054-b27beb80-b415-11ea-9e1f-6973d4a1046b.png)

<h3>Mask RCNN(2)</h3>

![2](https://user-images.githubusercontent.com/44195740/85227055-b445af00-b415-11ea-9e0d-cd89a02d5f91.png)

<h3>Detailer(CNN)</h3>

![3](https://user-images.githubusercontent.com/44195740/85227056-b576dc00-b415-11ea-9375-cfdce0b93906.png)