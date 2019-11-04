## anaconda 란?
* 수학,과학분야에서 자주 사용하는 패키지를 모아놓고 통합으로 서버관리를 해주는 파이썬<br> 가상환경 생성하여 각각 다른 버전으로 환경을 조성할 수 있음.

## 자주쓰는 pkgs
* numpy
* pandas
* opencv
* keras(Keras-gpu)
* matpoltlib

## command

* conda list
    * 해당 환경 내 패키지, 버전확인
* conda env
    * conda env remove -n "env name": 환경 삭제

* conda install
    * -c --channel
        * 해당 채널에서 받아옴 "conda-forge" "pkgs"
        * https://anaconda.org/ 패키지명 입력시 channel 과 version 확인가능
    * conda install "pkgs" : 패키지 설치

* conda remove

* conda create
    * -n --name : 가상환경 명 지정
    * ex) conda create -n env

* conda activate "env name" : 가상환경 활성화
* conda deactivate

## Conclusion
* conda create -n "env" python=3.6.x anaconda로 가상환경 생성시 conda version이 4.5로 생성되지만 min conda version = 4.7 이여서 문제 발생중 해당 가상환경의 install, update 불가능 (conda update conda 불가능)