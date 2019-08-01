Welcome to the EdgeBench wiki!
This is the repo for edge benchmarking applications and deployment procedures for EdgeBench

---
## What is EdgeBench?
EdgeBench is an open-source benchmark suite for serverless edge computing platforms. EdgeBench features these key applications: 

- A speech/audio-to-text decoder (uses [pocketsphinx-python](https://github.com/bambocher/pocketsphinx-python)) named Audio-Pipeline
- An image object recognition machine learning model (uses [MXNet](https://github.com/apache/incubator-mxnet)) named Image-Pipeline
- A facial detection program named Facedetect-Pipeline (uses [dlib](http://dlib.net/python/index.html))
- A scalar value generator emulating a temperature/humidity sensor named Scalar-Pipeline
- A thumbnail generator which resizes/shrinks images named Thumbnail-Pipeline (uses [Pillow](https://pillow.readthedocs.io/en/stable/))

Each application processes a bank of input data on an edge device and sends results to cloud storage. We target EdgeBench for two of the most popular edge computing platforms currently available, [AWS Greengrass](https://aws.amazon.com/greengrass/) and [Microsoft Azure IoT Edge](https://azure.microsoft.com/en-us/services/iot-edge/) , to compare not only the edge platforms to each other but also to the providers’ respective cloud-only alternatives. EdgeBench also provides cloud-based workload implementations.

---
## Getting Started
#### For more details look into the [QuickStart](https://github.com/akaanirban/edgebench_dev/wiki/Quick-Start)