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
[생성된 gridpack 경로](https://github.com/ico1036/WVA_study/blob/master/Sample_Generation/gridpack/gridpack_path.txt)    


### 2. CMS Workflow  

#### GEN-SIM-DIGI-AOD-MINIAOD-NANOAOD 순서로 Data 가공을 진행   

### github 에서  
[CMS Workflow 경로](https://github.com/ico1036/WVA_study/tree/master/Sample_Generation/pp2WVG_madspin_CMSWorkFlow)  

 - 가장 먼저 CMSSW 설치와, step1에 사용되는 코드를 받아옵니다  
[step1 코드](https://github.com/ico1036/WVA_study/blob/master/Sample_Generation/pp2WVG_madspin_CMSWorkFlow/setup_step1.sh)  
  

가장 기초 소스코드를 가져오는 부분 주석 제거  
```bash
#curl -s -k https://cms-pdmv.cern.ch/mcm/public/restapi/requests/get_fragment/SUS-RunIIFall18wmLHEGS-00028 --retry 3 --create-dirs -o Configuration/GenProduction/python/SUS-RunIIFall18wmLHEGS-00028-fragment.py
#[ -s Configuration/GenProduction/python/SUS-RunIIFall18wmLHEGS-00028-fragment.py ] || exit $?;
#scram b
#cd ../..
```

CMSDriver (step1 을 돌리는 python config file 을 생성 ) 하는 부분을 제외 하고 실행  
step1.sh 코드에 아래줄만 주석처리  
```bash
# cmsDriver command
cmsDriver.py Configuration/GenProduction/python/SUS-RunIIFall18wmLHEGS-00028-fragment.py --python_filename SUS-RunIIFall18wmLHEGS-00028_1_cfg.py --eventcontent RAWSIM,LHE --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM,LHE --fileout file:SUS-RunIIFall18wmLHEGS-00028.root --conditions 102X_upgrade2018_realistic_v11 --beamspot Realistic25ns13TeVEarly2018Collision --customise_commands process.RandomNumberGeneratorService.externalLHEProducer.initialSeed="int(${SEED})" --step LHE,GEN,SIM --geometry DB:Extended --era Run2_2018 --no_exec --mc -n $EVENTS || exit $? ;
```  

 - CMSSW_10_2_6 과 CMSSW_10_2_6/src/SUS-RunIIFall18wmLHEGS-00028_1_cfg.py 이 설치됨  
CMSSW_10_2_6/src/SUS-RunIIFall18wmLHEGS-00028_1_cfg.py 의 tar 파일 부분을 본인이 사용하는 gridpack 으로 변경  

 - 리컴파일 후 CMS Driver 실행  

리컴파일
```bash
#CMSSW_10_2_6 디렉토리 위치에서  
scram b -j 4
```  

다시 step1.sh 에서 주석처리 했던 CMSDriver... 주석 제거  
  
아래 curl 로 기초 코드 받아오는 부분은 다시 주석 넣기  
```bash
#curl -s -k https://cms-pdmv.cern.ch/mcm/public/restapi/requests/get_fragment/SUS-RunIIFall18wmLHEGS-00028 --retry 3 --create-dirs -o Configuration/GenProduction/python/SUS-RunIIFall18wmLHEGS-00028-fragment.py
#[ -s Configuration/GenProduction/python/SUS-RunIIFall18wmLHEGS-00028-fragment.py ] || exit $?;
#scram b
#cd ../..
```  

EVENTS=5 로 설정되어있는데 만들고 싶은 이벤트 개수로 변경  
source step1.sh 로 실행 하면 CMSDriver 가 돌아가면서  CMSSW_10_2_6/src/SUS-RunIIFall18wmLHEGS-00028_1_cfg.py 코드가 리셋업됨  
  
Event generation 시작!  
```bash
cmsRun SUS-RunIIFall18wmLHEGS-00028_1_cfg.py
```
