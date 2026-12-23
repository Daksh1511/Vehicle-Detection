# Vehicle detection

[Interactive case study](https://daksh1511.github.io/Vehicle-Detection/) · [Request details by email](mailto:dakshmprajapati@utexas.edu?subject=Request%20for%20details%20%E2%80%93%20Vehicle%20detection)

## Which detector handles changing weather?

At IIT Goa, our two-person team compared three detector variants under four image preparation strategies. The highest F1 came with a speed trade-off.

**97.45%** reported F1 for YOLOv5 with SE attention and seasonal augmentation.

We compared YOLOv5, YOLOv8 and YOLOv5 with squeeze-and-excitation attention. The seasonal transformations simulated rain, winter, fog and night. A separate experiment changed the crop around objects.

Daksh Prajapati and Abhishek Gill worked under Dr. Shitala Prasad. These are the team’s reported results. I cross-checked the 12 comparisons against both the report and slides. The earlier GitHub code predates the final study.

## Interpretation

In the seasonal comparison, attention increased F1 by 0.52 percentage points over plain YOLOv5. It did not win every setting. The team recorded 34.97 versus 41.67 frames per second. Timing depends on hardware. The public repository does not reproduce the full study.

## Earlier implementation

The code below follows [the upstream vehicle detection project](https://github.com/maryamboneh/vehicle-detection). This older code and its checkpoint are distinct from the later team comparisons above. The detailed report is available for discussion by email.

# Vehicle Detection
> Vehicle Detection Using Deep Learning and YOLO Algorithm.

![GitHub forks](https://img.shields.io/github/forks/maryamboneh/vehicle-detection)
![GitHub Repo stars](https://img.shields.io/github/stars/maryamboneh/vehicle-detection)
![GitHub closed issues](https://img.shields.io/github/issues-closed/maryamboneh/vehicle-detection)


*(Train YOLO v5 on a Custom Dataset)*


<p float="center">
  <img src="https://user-images.githubusercontent.com/72157067/156183131-b661ba59-22e5-4c73-b5a9-e0b0855cc68a.jpg" width="600" />
  <img src="https://user-images.githubusercontent.com/72157067/156183111-cb0f09bb-cfe1-490f-bccc-335748111107.jpg" width="600" /> 
</p>

## Installation

```sh
git clone https://github.com/MaryamBoneh/Vehicle-Detection
cd Vehicle-Detection
pip install -r requirements.txt
```

## Dataset

take or find vehicle images for create a special dataset for fine-tuning.

Train : 70%

Validition : 20%

Test : 10%


## Clone Vehicle-Detection Repository
```
git clone https://github.com/MaryamBoneh/Vehicle-Detection
cd Vehicle-Detection
pip install -r requirements.txt
```

## wandb

to have mAP, loss, confusion matrix, and other metrics, sign in www.wandb.ai.

```
pip install wandb
```

## Train

fine-tuning on a pre-trained model of yolov5.

```
python train.py --img 640 --batch 16 --epochs 50 --data dataset.yaml --weights yolov5m.pt
```

## Test

after train, gives you weights of train and you should use them for test.

```
python detect.py --weights runs/train/exp12/weights/best.pt --source test_images/imtest13.JPG
```


you can also use the weight file in path 'runs/train/exp12/weights/best.pt' without the train.
this weight is the result of 128 epoch train on the following dataset.

## My Vehicle Dataset
```
https://b2n.ir/vehicleDataset
```

## Contributing

1. Fork it (<https://github.com/MaryamBoneh/Vehicle-Detection>)
2. Create your feature branch (`git checkout -b feature/fooBar`)
3. Commit your changes (`git commit -am 'Add some fooBar'`)
4. Push to the branch (`git push origin feature/fooBar`)
5. Create a new Pull Request
