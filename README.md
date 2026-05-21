工程车辆数据集，已标注，YOLO标注，![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/08ff77e107a94c47bef504801c23d47d.png)


5000张，9个label。0.叉车 1.打桩机 2.异物 3.起重机 4.自卸车 5.鸟骸 6.混凝土泵车 7.塔吊 8.挖掘机![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6b2ea04d9cd7465a9bd9bbcac5cdbb2e.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8d5607443c7f44b0816a65723925603e.png)
好的，让我们详细地介绍如何使用YOLOv8训练工程车辆数据集。以下是完整的步骤：

### 1. 数据集准备

确保你的数据集已经按照YOLO格式标注，并且数据集结构如下：

```
construction_vehicle_dataset/
│
├── images/
│   ├── train/
│   ├── val/
│   └── test/
│
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
│
└── data.yaml
```

### 2. 数据集标注

确保每个标注文件是YOLO格式的，例如：

```txt
# Example YOLO format label file
0 0.5 0.5 0.1 0.1  # Class ID, x_center, y_center, width, height
1 0.6 0.6 0.1 0.1  # Class ID, x_center, y_center, width, height
```

### 3. 数据配置文件 (`data.yaml`)

创建一个`data.yaml`文件，用于配置数据集：

```yaml
train: ./construction_vehicle_dataset/images/train
val: ./construction_vehicle_dataset/images/val
test: ./construction_vehicle_dataset/images/test

nc: 9  # 类别数量（9类）
names: ['Forklift', 'PileDriver', 'Obstacle', 'Crane', 'DumpTruck', 'BirdCarcass', 'ConcretePump', 'TowerCrane', 'Excavator']  # 类别名称
```

### 4. 安装依赖

确保你已经安装了`ultralytics`库。如果没有安装，可以使用以下命令安装：

```bash
pip install ultralytics
```

### 5. 训练模型

使用以下命令训练YOLOv8模型：

```bash
python train.py --data ./construction_vehicle_dataset/data.yaml --img 640 --batch 16 --epochs 100 --name yolov8_construction_vehicle --weights yolov8n.pt
```

### 6. 详细步骤

1. **创建数据集目录结构**：
   ```bash
   mkdir -p construction_vehicle_dataset/images/train
   mkdir -p construction_vehicle_dataset/images/val
   mkdir -p construction_vehicle_dataset/images/test
   mkdir -p construction_vehicle_dataset/labels/train
   mkdir -p construction_vehicle_dataset/labels/val
   mkdir -p construction_vehicle_dataset/labels/test
   ```

2. **移动图片和标注文件**：
   将图片和标注文件分别移动到相应的目录中。

3. **创建`data.yaml`文件**：
   在`construction_vehicle_dataset`目录中创建`data.yaml`文件，并填写上述内容。

4. **训练模型**：
   使用上述命令训练模型。确保你已经安装了`ultralytics`库，并且路径正确。

### 7. 模型测试

训练完成后，你可以使用以下命令测试模型：

```bash
python val.py --data ./construction_vehicle_dataset/data.yaml --weights runs/train/yolov8_construction_vehicle/weights/best.pt
```

### 8. 模型推理

使用训练好的模型进行推理：

```bash
python detect.py --weights runs/train/yolov8_construction_vehicle/weights/best.pt --source path/to/image_or_video
```

### 9. 示例代码

以下是一个简单的Python脚本，用于使用训练好的模型进行推理：

```python
from ultralytics import YOLO

# 加载模型
model = YOLO('runs/train/yolov8_construction_vehicle/weights/best.pt')

# 推理
results = model('path/to/image_or_video')

# 显示结果
for result in results:
    boxes = result.boxes
    for box in boxes:
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        label = box.cls[0].item()
        print(f"Detected {model.names[int(label)]} at ({x1}, {y1}) to ({x2}, {y2})")
```

### 总结

通过上述步骤，你可以使用YOLOv8训练工程车辆数据集，并进行模型测试和推理。确保数据集结构正确，标注文件格式正确，并且路径配置正确
