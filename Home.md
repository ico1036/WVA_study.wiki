# Search for WZG production 위키 

## 샘플생성  

CMSSW 세팅  

- SCRAM ARCH 세팅  

```bash
#export SCRAM_ARCH=slc6_amd64_gcc650
export SCRAM_ARCH=slc6_amd64_gcc700
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
echo "$VO_CMS_SW_DIR $SCRAM_ARCH"
source $VO_CMS_SW_DIR/cmsset_default.sh
#voms-proxy-init -voms cms -valid 190:00
```  
 - CMSSW version 설치, Environmnet 셋업 (gridpack 작업시 여기는 생략)   
```bash
cmsrel CMSSW_10_2_6
cd CMSSW_10_2_6/src
cmsenv
```




Gridpack: Madgraph 에서 지원하는 Xsec, Feynman 다이어그램 등을 계산한 결과의 압축 팩, 이벤트 생성시 이 압축팩을 사전 생성 해 놓으면, Xsec 등의 정보는 받아쓰고, MontCarlo 방법으로 이벤트만 만들면 되므로 시간을 절약할 수 있다.  

### 1. **Gridpack 생성**  
Gridpack 은 Madgraph 로 만들 수 있다.  
편의를 위해 미리 모든 Generator 가 사전 세팅되어있는 패키지인 genproduction 을 이용한다.  
[Gridpack 에 대한 디렉토리는 여기를 참고하라](https://github.com/ico1036/WVA_study/tree/master/Sample_Generation/gridpack)  

- **Gen production 설치**  
```bash 
git clone https://github.com/cms-sw/genproductions.git                                                                                      
cd genproductions/bin/MadGraph5_aMCatNLO/
```  
- **Gen production 을 이용해서 Gridpack 만들기**  
Gridpack 을 만들기 위해서는 만들고 싶은 샘플의 **run card**,**proc card**,**madspin card**(NLO에서 decay 를 정의할 때만) 가 필요.  
위 정보를 담고있는 디렉토리를 cards 디렉토리 아래에 생성 한다.  
cards/example 에서 card 작성 방법의 예시를 볼 수 있다. 자기가 생성할 프로세스와 비슷한 경우를 찾아서 참고하면 된다  

[WZG production 에서 사용되는 card 모음](https://github.com/ico1036/WVA_study/tree/master/Sample_Generation/gridpack/cards)
```bash
./gridpack_generation.sh 디렉토리 이름 cards/디렉토리
```
### 2. CMS Workflow  

#### GEN-SIM-DIGI-AOD-MINIAOD-NANOAOD 순서로 Data 가공을 진행   

방법1 혹은 방법2 를 이용하여 CMSSW 기반 코드모음을 받을 수 있다.

1. CCP 유저라면
```bash
cp -r - CMSWorkFlow directory: /x5/cms/ycyang/MCProd/WZA .
```

2. github 에서  
[CMS Workflow 경로](https://github.com/ico1036/WVA_study/tree/master/Sample_Generation/CMS_workFlow)  
