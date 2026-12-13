# Résultats copiés depuis main.ipynb

## Nombre d'images par session (cellule 3)

```
Nombre total d'images : 25227

session
session_01    24517
session_02      228
session_03      482
dtype: int64
```

## Nombre d'images par action (délai 0) (cellule 6)

```
action
left        13850
stop         7398
forward      3153
backward      688
right         138
Name: count, dtype: int64
```

## Taille des splits (cellule 15)

```
split
train             17070
test               3583
val                3510
test_other_day      710
removed             354
Name: count, dtype: int64
```

## Actions par délai (sans stop) (cellule 17)

```
delay -200 ms: {'left': 13165, 'forward': 4870, 'backward': 883, 'right': 170}
delay -100 ms: {'left': 12714, 'forward': 4580, 'backward': 708, 'right': 120}
delay +0 ms: {'left': 13678, 'forward': 3128, 'backward': 668, 'right': 130}
delay +100 ms: {'left': 13577, 'forward': 3104, 'backward': 650, 'right': 124}
delay +200 ms: {'left': 13326, 'forward': 3056, 'backward': 660, 'right': 119}
```

## Poids des classes (cellule 23)

```
{'forward': 1.1524370738479262, 'backward': 2.8675211587063165, 'left': 0.7999441826158071, 'right': 0.7999441826158071}
```

## Entraînement de model1 (cellule 31)

```
Epoch 1/500 - 3s - accuracy: 0.7642 - loss: 0.7118 - val_accuracy: 0.7762 - val_loss: 0.6605
Epoch 2/500 - 3s - accuracy: 0.8691 - loss: 0.4462 - val_accuracy: 0.8012 - val_loss: 0.6980
Epoch 3/500 - 3s - accuracy: 0.8771 - loss: 0.3977 - val_accuracy: 0.7818 - val_loss: 0.6716
Epoch 4/500 - 3s - accuracy: 0.8831 - loss: 0.3565 - val_accuracy: 0.7573 - val_loss: 0.7740
Epoch 5/500 - 3s - accuracy: 0.8923 - loss: 0.3382 - val_accuracy: 0.7793 - val_loss: 0.7673
Epoch 6/500 - 3s - accuracy: 0.8932 - loss: 0.3307 - val_accuracy: 0.7233 - val_loss: 0.9287
Epoch 7/500 - 3s - accuracy: 0.8968 - loss: 0.3100 - val_accuracy: 0.8081 - val_loss: 0.6734
Epoch 8/500 - 3s - accuracy: 0.8951 - loss: 0.3059 - val_accuracy: 0.8197 - val_loss: 0.7651
Epoch 9/500 - 3s - accuracy: 0.9001 - loss: 0.2906 - val_accuracy: 0.7719 - val_loss: 0.7658
Epoch 10/500 - 3s - accuracy: 0.9016 - loss: 0.2768 - val_accuracy: 0.8145 - val_loss: 0.6612
Epoch 11/500 - 3s - accuracy: 0.9047 - loss: 0.2718 - val_accuracy: 0.8081 - val_loss: 0.6876
Early stopping, best epoch: 1
```

## model1 - val (cellule 34)

```
val - accuracy: 0.7762478485370051
              precision    recall  f1-score   support

     forward       0.59      0.59      0.59       343
    backward       0.18      0.29      0.22       101
        left       0.90      0.84      0.87      1818
       right       0.34      0.71      0.46        62

    accuracy                           0.78      2324
   macro avg       0.50      0.61      0.53      2324
weighted avg       0.81      0.78      0.79      2324
```

## model1 - val + val retourné (cellule 35)

```
val + val retourné - accuracy: 0.7775387263339071
              precision    recall  f1-score   support

     forward       0.59      0.59      0.59       686
    backward       0.19      0.29      0.23       202
        left       0.85      0.84      0.85      1880
       right       0.87      0.84      0.85      1880

    accuracy                           0.78      4648
   macro avg       0.63      0.64      0.63      4648
weighted avg       0.79      0.78      0.78      4648
```

## model1 - test (cellule 36)

```
test - accuracy: 0.812369701181376
              precision    recall  f1-score   support

     forward       0.61      0.54      0.58       446
    backward       0.30      0.47      0.37       120
        left       0.90      0.89      0.90      2293
       right       0.07      0.16      0.10        19

    accuracy                           0.81      2878
   macro avg       0.47      0.51      0.48      2878
weighted avg       0.83      0.81      0.82      2878
```

## model1 - test + retourné (cellule 37)

```
test + retourné - accuracy: 0.8144544822793607
              precision    recall  f1-score   support

     forward       0.61      0.56      0.59       892
    backward       0.32      0.44      0.37       240
        left       0.88      0.89      0.88      2312
       right       0.89      0.88      0.89      2312

    accuracy                           0.81      5756
   macro avg       0.68      0.69      0.68      5756
weighted avg       0.82      0.81      0.82      5756
```

## model1 - test autre jour (cellule 38)

```
test_other_day - accuracy: 0.6730769230769231
              precision    recall  f1-score   support

     forward       0.67      0.77      0.72        73
    backward       1.00      0.19      0.31        81
        left       0.71      0.91      0.80       191
       right       0.00      0.00      0.00        19

    accuracy                           0.67       364
   macro avg       0.60      0.47      0.46       364
weighted avg       0.73      0.67      0.63       364
```

## model1 - test autre jour + retourné (cellule 39)

```
test_other_day + retourné - accuracy: 0.6593406593406593
              precision    recall  f1-score   support

     forward       0.63      0.77      0.69       146
    backward       1.00      0.18      0.30       162
        left       0.66      0.83      0.73       210
       right       0.65      0.78      0.71       210

    accuracy                           0.66       728
   macro avg       0.73      0.64      0.61       728
weighted avg       0.72      0.66      0.62       728
```

## Entraînement des réseaux pré-entraînés (cellule 48)

```
[1/12] resnet18, frozen, seed 0: macro F1 0.703, best step 2400/3400, 1.0 min
[2/12] resnet18, frozen, seed 1: macro F1 0.698, best step 2400/3400, 1.2 min
[3/12] resnet18, finetune, seed 0: macro F1 0.797, best step 2400/3400, 2.1 min
[4/12] resnet18, finetune, seed 1: macro F1 0.774, best step 900/1900, 1.2 min
[5/12] mobilenet_v3_large, frozen, seed 0: macro F1 0.641, best step 3600/4000, 3.5 min
[6/12] mobilenet_v3_large, frozen, seed 1: macro F1 0.629, best step 1900/2900, 2.6 min
[7/12] mobilenet_v3_large, finetune, seed 0: macro F1 0.769, best step 1600/2600, 4.3 min
[8/12] mobilenet_v3_large, finetune, seed 1: macro F1 0.774, best step 2300/3300, 5.4 min
[9/12] efficientnet_b0, frozen, seed 0: macro F1 0.686, best step 1100/2100, 2.6 min
[10/12] efficientnet_b0, frozen, seed 1: macro F1 0.681, best step 1000/2000, 2.4 min
[11/12] efficientnet_b0, finetune, seed 0: macro F1 0.771, best step 1900/2900, 6.9 min
[12/12] efficientnet_b0, finetune, seed 1: macro F1 0.777, best step 4000/4000, 9.2 min
```

## Score final du meilleur réseau (ResNet18 fine-tuning) (cellule 52)

```
Best model: resnet18_finetune_s0
test + retourné - resnet18_finetune_s0 - accuracy: 0.8528078130449948
              precision    recall  f1-score   support

     forward       0.65      0.70      0.67       916
    backward       0.51      0.62      0.56       232
        left       0.93      0.87      0.90      2293
       right       0.91      0.92      0.92      2293

    accuracy                           0.85      5734
   macro avg       0.75      0.78      0.76      5734
weighted avg       0.86      0.85      0.86      5734

test_other_day + retourné - resnet18_finetune_s0 - accuracy: 0.7851123595505618
              precision    recall  f1-score   support

     forward       0.56      0.87      0.68       142
    backward       0.99      0.79      0.88       160
        left       0.82      0.73      0.77       205
       right       0.87      0.78      0.82       205

    accuracy                           0.79       712
   macro avg       0.81      0.79      0.79       712
weighted avg       0.82      0.79      0.79       712
```
