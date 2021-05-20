# ORTModule Bug Bash instructions

See also: https://github.com/pytorch/ort

## Prerequisites

* A machine with at least one GPU
* Docker
* PyTorch training script

## Setup

* Download a dockerfile

  e.g. `wget https://raw.githubusercontent.com/pytorch/ort/main/docker/Dockerfile.ort-cu111-cudnn8-devel-ubuntu18.04`
  
* Build a docker image

  e.g. `docker build -f Dockerfile.ort-cu111-cudnn8-devel-ubuntu18.04 -t ort.cu111 .`
  
  
## Add ORTModule to your training script


  
* Import ORTModule 

  e.g. https://github.com/pytorch/ort/blob/main/tests/bert_for_sequence_classification.py#L19
  
* Wrap your model in ORTModule

  e.g. https://github.com/pytorch/ort/blob/main/tests/bert_for_sequence_classification.py#L378

## Run

* Run the container

  e.g. `docker run -it --gpus all --name my-experiments ort.cu111:latest`
  
* Download your training script

  e.g. `wget https://raw.githubusercontent.com/pytorch/ort/main/tests/bert_for_sequence_classification.py`

* Install any dependencies of your training script

  e.g. `pip install wget pandas sklearn transformers`
  
* Run the training script

  e.g. `python bert_for_sequence_classification.py`
  
  
## Chat 

Chat with the team in the meeting chat

Raise issues in this repo

## Troubleshooting

### Known errors

You will likely see this error. There is a fix in progress for this.

```
root@2cd43d3e8c68:/workspace# python bert_for_sequence_classification.py
2021-05-20 17:17:14.686143914 [E:onnxruntime:Default, provider_bridge_ort.cc:568 Ensure] Failed to load library libonnxruntime_providers_shared.so with error: libonnxruntime_providers_shared.so: cannot open shared object file: No such file or directory
2021-05-20 17:17:14.686185312 [W:onnxruntime:Default, onnxruntime_pybind_state.cc:2201 pybind11_init_onnxruntime_pybind11_state] Init provider bridge failed.
```
