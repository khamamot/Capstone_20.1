### Research Question
Can objects in images be reliably (above 80%) determined using YOLO (You Only Look Once) methods?

### Data Source
https://www.kaggle.com/datasets/a7madmostafa/bdd100k-yolo

### Expected Results
I expect to be able to identify objects with at least 80% accuracy

### Why Is This Question Important
This is important for use in autonomous vehicles being able to detect and identify nearby objects that may need to be avoided (such as other cars) or may hold important information (such as traffic lights). As autonomous vehicles become more prevalent, more accurate object identification methods will be more crucial.

### Results
Using a single epoch, YOLO was unable to reach the 80% ideal threshold, but it may reash the threshold if the number of epochs was increased. I was unable to do this because I lacked sufficient time (each epoch required ~15 hours to complete)