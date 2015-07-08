***
### This page describes the TTree branches contained in the FlatTuple produced by FlatTupleGenerator
***

#### FlatTuple General Structure :

1. The root file produced by FlatTupleGenerator EDAnalyzer will be named **FlatTuple.root** if produced locally.
2. In the case that the file was produced using CRAB, there will be a ~random set of characters appended to the fileName : **FlatTuple_9_1_YMw.root**, in this case the 9 means this was the 9th CRAB job, the 1 means run attempt 1, and YMw are random (I think) 
3. The **NAME** parameter given to the FlatTupleGenerator module in the python config file determines the name of the folder holding the FlatTuple, this allows for multiple invocations of the FlatTupleGenerator in one run (for example once with NAME=PASSCUTS and a 2nd time with NAME=NOCUTS, results in 2 TTrees in the root file PASSCUTS/FlatTuple and  NOCUTS/FlatTuple)
4. Each diTau pair consists of 2 lepton '**legs**' indicated by the '**leg1**' and '**leg2**' strings within branch names, the order is based on **electron > muon > tau**. In the case of tau+tau, electron+electron, and muon+muon, the ordering is based on the mini-AOD original collection order **NOTE: this may change in the future**
5. All leg1_ and leg2_ quantities are present for all leptons even in cases where they are not relevant (for example a tauID variable for a muon); this means it is critical to check **leg1_leptonType and leg2_leptonType** before using any lepton related info.
6. **Every 'diTau' pair is treated as an independent entry in the FlatTuple**. For example suppose an event has 3 leptons A, B, and C.  For this event the FlatTuple would contain 3 separate entries one each for AB, AC, and BC. In the FlatTuple, the pairRank variable (see below) is the key to distinguishing between the different lepton combinations in a single event. An example is shown in the table, where the pair with visible mass = 75.99 GeV is the 'best' pair for this event:

| **Run,Event,luminosityBlock** | **visible diTau Mass** | **pairRank** |
|:------------- |:-------------|:-------------|
| 1, 9647, 97 | 75.99 | 0 |
| 1, 9647, 97 | 87.83 | 1 |
| 1, 9647, 97 | 117.72 | 2 |


***
#### Table of TTree Branches

(scroll right to see the full description)

for each pair, the following info is available in the FlatTuple:


| **Variable Name(s) in FlatTupe** | **C++ Type** | **Description** |
|:-------------|:-------------|:-------------|
|  treeInfoString      | std::string | equal to the NAME_ parameter passed to the FlatTupleGenerator and is identical to the folder name containing the FlatTuple TTree |
| AppliedLepCuts      | std::vector\<std::string\>      | the cuts applied to the current tree, a complete record of all known cut strings in the LeptonCutVecSrc VPSet, **does not indicate pass/fail** for a given event, but serves as a reminder of what settings were used during FlatTuple production|
| run      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().run() |
| event      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().event() |
| luminosityBlock      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().luminosityBlock() |
| isRealData | bool | 1 if data, 0 if MC (be careful of embedded samples which may mix MC & data!)|
| pairRank | unsigned int | ranking of a diTau pair within a given event (**pairRank==0 indicates the 'best' pair**), see : DavisRunIITauTau/FlatTupleGenerator/interface/PairRankHelper.h |
| isOsPair | int | 1 if sign(leg1)!=sign(leg2), 0 otherwise | 
| CandidateEventType | int | tells you if tau+tau, muon+tau, etc. see TupleObjects/interface/TupleCandidateEventTypes.h |
| TauEsNumberSigmasShifted | float | number of sigmas the tau ES has been shifted from the nominal setting in mini-AOD |
| SVMass | double | SVFit Mass could have used pfMET or mvaMET, see TupleConfigurations/python/ConfigNtupleContent_cfi.py | 
| VISMass | double | the visible mass based on leg1 and leg2 reco 4-vectors | 
| MTmvaMET_leg1 | double | the transvers mass (MT) using the mvaMET and leg1 | 
| MTmvaMET_leg2 | double | the transvers mass (MT) using the mvaMET and leg2 | 
| MTpfMET_leg1 | double | the transvers mass (MT) using the PFMET and leg1 | 
| MTpfMET_leg2 | double | the transvers mass (MT) using the PFMET and leg2 | 
| mvaMET <br> mvaMETphi | double | the MVA MET and MVA MET Phi  - computed pairwise for leg1 and leg2 |
|mvaMET_cov00 <br> mvaMET_cov01 <br> mvaMET_cov10 <br>mvaMET_cov11 | double | MVA MET significnace matrix elements 00,01,10, and 11 |
| pfMET <br> pfMETphi | double | the PF MET and PF MET Phi  - computed pairwise for leg1 and leg2 |
|pfMET_cov00 <br> pfMET_cov01 <br> pfMET_cov10 <br>pfMET_cov11 | double | PF MET significnace matrix elements 00,01,10, and 11 |
| leg1_leptonType <br> leg2_leptonType | int | the lepton flavor see TupleObjects/interface/TupleLeptonTypes.h|
| leg1_pt <br> leg1_eta <br> leg1_phi <br> leg1_M | double | the reco 4-vector components of leg1 |
| leg2_pt <br> leg2_eta <br> leg2_phi <br> leg2_M | double | the reco 4-vector components of leg2 |
| leg1_gen_pt <br> leg1_gen_eta <br> leg1_gen_phi <br> leg1_gen_M | double | the PAT embedded gen-match object's 4-vector components for leg1 |
| leg2_gen_pt <br> leg2_gen_eta <br> leg2_gen_phi <br> leg2_gen_M | double | the PAT embedded gen-match object's 4-vector components for leg2 |
| leg1_genMother_pt <br> leg1_genMother_eta <br> leg1_genMother_phi <br> leg1_genMother_M | double | the PAT embedded gen-match object's mother's 4-vector components for leg1 |
| leg2_genMother_pt <br> leg2_genMother_eta <br> leg2_genMother_phi <br> leg2_genMother_M | double | the PAT embedded gen-match object's mother's 4-vector components for leg2 |
| leg1_genJet_pt <br> leg1_genJet_eta <br> leg1_genJet_phi <br> leg1_genJet_M | double | the PAT embedded gen-Jet object's 4-vector components for leg1 (relevant for taus) |
| leg2_genJet_pt <br> leg2_genJet_eta <br> leg2_genJet_phi <br> leg2_genJet_M | double | the PAT embedded gen-Jet object's 4-vector components for leg2 (relevant for taus) |
| leg1_dz <br> leg2_dz | float | lepton dz see CustomPatCollectionProducers/src/{Electron,Muon,Tau}Clones.cc |
| leg1_dxy <br> leg2_dxy | float | lepton dxy see CustomPatCollectionProducers/src/{Electron,Muon,Tau}Clones.cc |
| leg1_EffectiveArea <br> leg2_EffectiveArea | float | the effective area, see CustomPatCollectionProducers/src/{Electron,Muon}Clones.cc |
| leg1_charge <br> leg2_charge | int | lepton sign |
| leg1_PFpdgId <br> leg2_PFpdgId | int | the PDG ID code assigned by the **PF reconstruction**|
| leg1_GENpdgId <br> leg2_GENpdgId | int | the PDG ID code of the **PAT-embedded generator particle match** |
| leg1_GENMOTHERpdgId <br> leg2_GENMOTHERpdgId | int | the PDG ID code of the PAT-embedded generator particle match's mother |
| leg1_IP <br> leg2_IP | float | IP, see CustomPatCollectionProducers/src/{Electron,Muon}Clones.cc |
| leg1_IPerror <br> leg2_IPerror | float | error on IP, see CustomPatCollectionProducers/src/{Electron,Muon}Clones.cc |
| leg1_PUchargedHadronIso <br> leg2_PUchargedHadronIso | float | isolation related quantity see CustomPatCollectionProducers/src/LeptonRelativeIsolationTool.cc  |
| leg1_chargedHadronIso <br> leg2_chargedHadronIso | float | isolation related quantity see CustomPatCollectionProducers/src/LeptonRelativeIsolationTool.cc |
| leg1_neutralHadronIso <br> leg2_neutralHadronIso | float | isolation related quantity see CustomPatCollectionProducers/src/LeptonRelativeIsolationTool.cc  |
| leg1_photonIso <br> leg2_photonIso | float | isolation related quantity see CustomPatCollectionProducers/src/LeptonRelativeIsolationTool.cc  |
| leg1_DepositR03ECal <br> leg2_DepositR03ECal | float |  muon isolationR03 quantity, see /CustomPatCollectionProducers/src/MuonClones.cc |
| leg1_DepositR03Hcal <br> leg2_DepositR03Hcal | float | muon isolationR03 quantity, see /CustomPatCollectionProducers/src/MuonClones.cc |
| leg1_DepositR03TrackerOfficial <br> leg2_DepositR03TrackerOfficial | float | muon isolationR03 quantity, see /CustomPatCollectionProducers/src/MuonClones.cc |
| leg1_isGlobalMuon <br> leg2_isGlobalMuon <br> leg1_isGoodGlobalMuon <br> leg2_isGoodGlobalMuon <br> leg1_passesMediumMuonId <br> leg2_passesMediumMuonId <br> leg1_isLooseMuon <br> leg2_isLooseMuon <br> leg1_isPFMuon <br> leg2_isPFMuon <br> leg1_isSoftMuon <br> leg2_isSoftMuon <br> leg1_isTightMuon <br> leg2_isTightMuon <br> leg1_isTrackerMuon <br> leg2_isTrackerMuon <br> leg1_muonCombQualChi2LocalPosition <br> leg2_muonCombQualChi2LocalPosition <br> leg1_muonCombQualTrkKink <br> leg2_muonCombQualTrkKink <br> leg1_muonGlobalTrackNormChi2 <br> leg2_muonGlobalTrackNormChi2 <br> leg1_muonInnerTrkValidFraction <br> leg2_muonInnerTrkValidFraction <br> leg1_muonSegmentCompatibility <br> leg2_muonSegmentCompatibility | float | muon ID related quanties, see CustomPatCollectionProducers/src/MuonClones.cc |
|leg1_raw_electronMVA <br> leg2_raw_electronMVA <br> leg1_passFail_electronMVA <br> leg2_passFail_electronMVA <br> leg1_SuperClusterEta <br> leg2_SuperClusterEta <br> leg1_hadronicOverEm <br> leg2_hadronicOverEm <br> leg1_isEB <br> leg2_isEB <br> leg1_isEBEEGap <br> leg2_isEBEEGap <br> leg1_isEBEtaGap <br> leg2_isEBEtaGap <br> leg1_isEBPhiGap <br> leg2_isEBPhiGap <br> leg1_isEE <br> leg2_isEE <br> leg1_isEEDeeGap <br> leg2_isEEDeeGap <br> leg1_isEERingGap <br> leg2_isEERingGap <br> leg1_deltaEtaSuperClusterTrackAtVtx <br> leg2_deltaEtaSuperClusterTrackAtVtx <br> leg1_deltaPhiSuperClusterTrackAtVtx <br> leg2_deltaPhiSuperClusterTrackAtVtx <br> leg1_sigmaEtaEta <br> leg2_sigmaEtaEta <br> leg1_sigmaIetaIeta <br> leg2_sigmaIetaIeta <br> leg1_sigmaIphiIphi <br> leg2_sigmaIphiIphi <br> leg1_numberOfMissingInnerHits <br> leg2_numberOfMissingInnerHits <br> leg1_numberOfMissingOuterHits <br> leg2_numberOfMissingOuterHits <br> leg1_numberOfTrackHits <br> leg2_numberOfTrackHits <br> leg1_passConversionVeto <br> leg2_passConversionVeto | float | electron ID related quanties, see CustomPatCollectionProducers/src/ElectronClones.cc |