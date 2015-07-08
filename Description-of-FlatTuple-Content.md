**This page describes the TTree branches contained in the FlatTuple produced by FlatTupleGenerator**



| **Variable Name in FlatTupe** | **C++ Type** | **Description** |
|:------------- |:-------------|:-------------|
|  treeInfoString      | std::string | equal to the NAME_ parameter passed to the FlatTupleGenerator and is identical to the folder name containing the FlatTuple TTree |
| AppliedLepCuts      | std::vector\<std::string\>      | the cuts applied to the current tree, a complete record of all known cut strings in the LeptonCutVecSrc VPSet, **does not indicate pass/fail** for a given event, but serves as a reminder of what settings were used during FlatTuple production|
| run      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().run() |
| event      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().event() |
| luminosityBlock      | unsigned int    | from const edm::Event& iEvent, is set to iEvent.id().luminosityBlock() |
| isRealData | bool | 1 if data, 0 if MC (be careful of embedded samples which may mix MC & data!)|
| pairRank | unsigned int | ranking of a diTau pair within a given event (**pairRank==0 indicates the 'best' pair**), see : DavisRunIITauTau/FlatTupleGenerator/interface/PairRankHelper.h |

