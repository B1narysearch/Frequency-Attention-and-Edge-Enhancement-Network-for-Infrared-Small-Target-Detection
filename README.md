# Frequency-Attention-and-Edge-Enhancement-Network-for-Infrared-Small-Target-Detection

## Training
The training command is very simple like this:
```
python main --dataset-dir --batch-size --epochs --lr --mode 'train'
```

For example:
```
python main.py --dataset-dir '/dataset/IRSTD-1k' --batch-size 4 --epochs 400 --lr 0.05 --mode 'train'
```

## Testing
You can test the model with the following command:
```
python main.py --dataset-dir '/dataset/IRSTD-1k' --batch-size 4 --mode 'test' --weight-path '/weight/IRSTD-1k_weight.tar'
```


## Quantative Results
| Dataset         | mIoU (x10(-2)) | Pd (x10(-2))|  Fa (x10(-6)) | Weights|
| ------------- |:-------------:|:-----:|:-----:|:-----:|
| IRSTD-1k | 69.31 | 95.07 | 9.15 | [IRSTD-1k_weights] |
| NUDT-SIRST | 85.31 | 98.15 | 7.81 | [NUDT-SIRST_weights]|

## Dataset Info
```
main
    dataset
        IRSTD-1k
            ...
        NUDT
            ...
```

