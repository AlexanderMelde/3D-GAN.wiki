# Quickstart: 3D Chair Visualisation (3dgan-release, Torch)
Zeigt einen mit sehr wenigen Epochen während des Docker-Container-Builds trainierten beispielhaften Stuhl.

1. `cd lfm_base`
1. `source ./prepare_host`
1. `./build.sh`
1. `./run.sh`
1. `python /root/3dgan/visualization/python/visualize.py /root/3dgan/output/chair_demo.mat -u 0.9 -t 0.1 -i 1 -mc 2`

# Quickstart: 3D Chair Generation (3dgan-release, Torch)
Generiert beispielhafte Stühle mit *3dgan-release* [[WU16]](Dokumentation/Quellenangaben) und GPU-Unterstützung.

1. `cd lfm_base`
1. `source ./prepare_host`
1. `./build.sh`
1. `./run.sh`
1. `cd ~/3dgan && th main.lua -gpu 0 -class chair`

Details siehe [Entwicklungsverlauf](Dokumentation/Entwicklungsverlauf)

# Quickstart: 3D Chair Generation (3D-IWGAN, Tensorflow)
Generiert beispielhafte Stühle mit *3D-IWGAN* [[SM17]](Dokumentation/Quellenangaben) und GPU-Unterstützung.

1. `cd lfm_tensorflow`
1. `source ./prepare_host`
1. `./build.sh`
1. `./run.sh`
1. `cd ~/3dIWGAN/3D-Generation/ && python 32-3D-IWGan.py --name "lfmTestChair" --data "data/train/chair" -e 1500`

Details siehe [Entwicklungsverlauf](Dokumentation/Entwicklungsverlauf)

# Quickstart: 3D Chair Generation & Interpolation (coms-project)
Generiert beispielhafte Stühle mit *coms-projects* [[RP17]](Dokumentation/Quellenangaben) und GPU-Unterstützung, interpoliert zwischen zwei dieser Stühle, speichert die interpolierten 3D-Objekte und öffnet ein Programm zum Betrachten dieser.

1. `cd lfm_coms`
1. `source ./prepare_host`
1. `./build.sh`
1. `./run.sh`
1. `cd ~/include/ && ./interpolation.sh`

Details siehe [Interpolation](Dokumentation/Interpolation)