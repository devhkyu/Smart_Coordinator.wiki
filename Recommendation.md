# Situation Recommendation
### 1. Image Preprocessing
![](http://thumb2.photo.cloud.naver.com/3472428849569028904?type=m3&setidc=2&filelink=GUdp6eTcJbZlL9H6l/nGkKPREsOPpfDFncEIPOBtHVXgKUxIiQdAhDFHlBgx8oAPsj7tpABsbzIm0QAYkg9LGQk=&authtoken=l5q0cAsiNxvsfHP8E7Q+RQI=)
1) Get clothes in images using Mask R CNN.
2) Resize masked clothes for CNN.
3) Combine top(shirts) and bottom(pants) in one (64, 128) image. 

### 2. Situation Classification: CNN Model
![](http://thumb1.photo.cloud.naver.com/3472428849569028905?type=m3&setidc=2&filelink=GUdp6eTcJbZlL9H6l/nGkPIEx5WzFxWM+JDPQB5QkUTgKUxIiQdAhDFHlBgx8oAPHpzrs1OI/YxDQzg/pfKSDwk=&authtoken=j/m7DC9pUhSC9OWou+7gYQI=)
1) Image Classification using CNN.
2) Labeling images by categories.
```ruby
for idx, cat in enumerate(categories):
    # labeling
    label = [0 for i in range(num_cat)]
    label[idx] = 1
    # image directory
    image_dir = lookbook + "/" + cat
    files = glob.glob(image_dir+"/*.jpg")
    print(len(files))
    for i, f in enumerate(files):
        # img -> rgb
        img = Image.open(f)
        img = img.convert("RGB")
        img = img.resize((image_w, image_h))

        # transform to numpy array
        data = np.asarray(img)
        X.append(data)
        Y.append(label)
```
3) Modeling CNN
(Activation Function: relu, softmax / Overfit Prevention: dropout).<br>
using keras Library<br>
```ruby
from keras.models import Sequential
from keras.layers import MaxPooling2D
from keras.layers import Conv2D
from keras.layers import Activation, Dropout, Flatten, Dense

model = Sequential()
model.add(Conv2D(32, (3, 3), input_shape=train_X.shape[1:], padding='same'))
model.add(Activation('relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Dropout(0.25))
```
<hr>

# Item-based Recommendation
This is item-based recommendation