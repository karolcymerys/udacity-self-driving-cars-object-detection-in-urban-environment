# Udacity Self Driving Cars - Object Detection 

![Demo](./data/output.gif)

This is solution of Project #1 in Self Driving Cars program.

This project aims to build object detection models to detect and classify objects using data from [Waymo dataset](https://waymo.com).
In order to solve this problem TensorFlow Object Detection API and three pre-trained models were employed:
- pre-trained **ResNet18** model with fine-tuned head adjusted for regression problem
- pre-trained **ResNet101** model with fine-tuned head adjusted for regression problem

This project utilizes **AWS Cloud** and **AWS SageMaker** to perform following steps:
- Efficient Det 640x640
- Faster R-CNN ResNet50 V1 640x640
- SSD MobileNet V2 FPNLite 640x640

## Try it yourself

### Requirements

- AWS Cloud

Please note that following the steps below will incur costs for your AWS account.

1. Go to AWS Management Console and SageMaker AI
2. Create new SageMaker studio domain with default IAM role
3. Enable Docker support for SageMaker Studio
4. Go to IAM
5. Attach IAM policies `AmazonS3FullAccess` and `AmazonEC2ContainerRegistryFullAccess` to default IAM role created for your SageMaker studio domain
6. Open you SageMaker studio domain
7. Run JupyterLab
8. Clone repository `https://github.com/karolcymerys/udacity-self-driving-cars-object-detection-in-urban-environment.git`
9. Open `1_model_trainin/1_train_model.ipynb` or `2_model_inference/1_inference.ipynb` and follow instructions in notebook
10. You're ready to start
11. Once you finish remember to stop started instance like JupyterLab, SageMaker Training Job, SageMaker Endpoint

## Project structure

```text
udacity-self-driving-cars-object-detection-in-urban-environment/
├── 1_model_training/                  # Folder containing artifacts for first part of project
├   ├── docker/                        # Folder containing Dockerfile and build script
├   ├   ├── build_and_push.sh          # Shell script to build and push Docker image to AWS ECR
├   ├   └── Dockerfile                 # Dockerfile
├   ├── source_dir/                    # Folder containing source code for training model
├   ├   ├── efficient_net/             # Folder containing artifacts for EfficientDet model
├   ├   ├── faster_r_cnn_resnet_50_v1/ # Folder containing artifacts for Faster R-CNN ResNet50 V1 640x640
├   ├   └── ssd_mobilenet_v2/          # Folder containing artifacts for SSD MobileNet V2 model
├   ├── 1_train_model.html             # Jupyter Notebook for training model as HTML file
├   └── 1_train_model.ipynb            # Jupyter Notebook for training model
├── 2_model_inference/                 # Folder containing artifacts for second part of project
├   ├── 2_inference.html               # Jupyter Notebook for inference as HTML file
├   └── 2_inference.ipynb              # Jupyter Notebook for inference
├   └── visualization_utils.py         # Python script for visualization of inference results
├── assets/                            # Folder containing screenshots of loss chars from Tensorboard
├── data/                              # Folder containing data for inference
└── README.md                          # Readme file
```
