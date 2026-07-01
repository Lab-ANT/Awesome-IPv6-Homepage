#  awesome IPv6 Network Measurement

This repository summarizes the **research outcomes of our group**, including **papers and open-source implementations**, aiming to further advances in IPv6 measurement.

We welcome collaborations and contributions.  
If interested, please contact: <zpcai@nudt.edu.cn>

##  Table of Contents
- [Large-scale IPv6 Network Mapping System](#system)
- [Surveys](#survey) 
- [Papers and Codes](#paper)
    - [IPv6 Network Assets Scanning](#host)
    - [Topology Discovery](#topology)
    - [Device Fingerprinting](#fingerprint)
    - [Traffic Measurement and Analysis](#traffic)


## <span id="system">Large-scale IPv6 Network Mapping System - Pixiu </span>

We develop a **large-scale IPv6 network mapping system - Pixiu** that systematically identifies, categorizes, and analyzes network assets in the IPv6 Internet through active probing, with a focus on efficient address and routing traversal strategies to maximize coverage and discovery efficiency under limited probing resources. [Homepage](https://pxmapping.cn/)

![System Dashboard](figures/dashboard.gif)


## <span id="survey">Important Survey Papers</span>

- Survey on Target-Generated IPv6 Network Address Scanning [Paper](https://crad.ict.ac.cn/article/doi/10.7544/issn1000-1239.202330335)

## <span id="paper">Papers </span>
### <span id="host">IPv6 Network Assets Scanning</span> 

IPv6 Network Assets Scanning focuses on the systematic discovery of active and reachable network assets in the IPv6 network, including end hosts, router interfaces, and other networked devices. This process typically encompasses both active scanning and passive monitoring. Due to the vastness of the IPv6 address space, it involves research into constructing efficient address space traversal strategies and optimizing methods to enhance both detection coverage and accuracy.

- HMap: Efficient Internet-Wide IPv6 Scanning With Dynamic Search [Paper](https://ieeexplore.ieee.org/abstract/document/11397105/) | [Code](https://github.com/hbn1987/6Scan)
<br> *IEEE Transactions on Network and Service Management, 2026*

- Efficient internet-wide IPv6 router interface discovery and service  analysis [Paper](https://academic.oup.com/comjnl/advance-article-abstract/doi/10.1093/comjnl/bxag023/8514486) | [Code](https://github.com/yangzz02/Htrace6)
<br> *The Computer Journal, 2026*

- 6Seeks: A Global IPv6 Network Periphery Scanning System [Paper](https://ieeexplore.ieee.org/abstract/document/11037610/) | [Code](https://github.com/latteyt/6Seeks) 
<br> *IEEE/ACM Transactions on Networking, 2025*  

- Pruning as Scanning: Towards Internet-Wide IPv6 Network Periphery Discovery [Paper](https://ieeexplore.ieee.org/abstract/document/11044733) 
<br>*IEEE INFOCOM, 2025*

- Sweeping the IPv6 Internet: High-Efficiency Router Interface Discovery with Weighted Sampling [Paper](https://ieeexplore.ieee.org/abstract/document/10729647/) | [Code](https://github.com/latteyt/Sweeper)
<br> *IEEE/ACM Transactions on Networking, 2024* 

- Efficient IPv6 router interface discovery [Paper](https://ieeexplore.ieee.org/abstract/document/10621168) | [Code](https://github.com/latteyt/Treestrace)
<br>*IEEE INFOCOM, 2024*

- Search in the Expanse: Towards Active and Global IPv6 Hitlists [Paper](https://lab-ant.github.io/Papers/2023/Search%20in%20the%20Expanse%20Towards%20Active%20and%20Global%20IPv6%20Hitlists.pdf) | [Code](https://github.com/hbn1987/6Scan)
<br> *IEEE INFOCOM, 2023*  

- 6Scan: A High-Efficiency Dynamic Internet-Wide IPv6 Scanner with Regional Encoding  [Paper](https://ieeexplore.ieee.org/abstract/document/10012428) | [Code](https://github.com/hbn1987/6Scan)
<br> *IEEE/ACM Transactions on Networking, 2023*  

- 6Forest: An Ensemble Learning-Based Approach to Target Generation for Internet-Wide IPv6 Scanning [Paper](https://lab-ant.github.io/Papers/2022/6Forest_An_Ensemble_Learning-based_Approach_to_Target_Generation_for_Internet-wide_IPv6_Scanning.pdf) | [Code](https://github.com/Lab-ANT/6Forest)
<br> *IEEE INFOCOM, 2022*

- 6Graph: A Graph-Theoretic Approach to Address Pattern Mining for Internet-Wide IPv6 Scanning [Paper](https://lab-ant.github.io/Papers/2022/6Graph%20Agraph-theoreticapproachtoaddresspatternminingfor.pdf) | [Code](https://github.com/Lab-ANT/6Graph)
<br> *Computer Networks, 2022*

- 6Hit: A Reinforcement Learning-Based Approach to Target Generation for Internet-Wide IPv6 Scanning [Paper](https://webhome.cs.uvic.ca/~wkui/papers/IPv6Scanning.pdf) | [Code](https://github.com/hbn1987/6Scan)
<br> *IEEE INFOCOM, 2021*

### <span id="topology">Topology Discovery</span> 
Topology Discovery focuses on the identification and reconstruction of connectivity relationships, path structures, hierarchical distributions, and Inter-Autonomous System (Inter-AS) path information among network nodes. Key research areas include designing efficient path probing strategies, constructing hierarchical network models, identifying routing paths between Autonomous Systems, and performing path reconstruction and link inference.

- Realizing Personalized and Adaptive Inference of AS Paths with a Generative and Measurable Process [Paper](https://ieeexplore.ieee.org/abstract/document/10772694/)
<br> *IEEE/ACM Transactions on Networking, 2024*

- Realizing Fine-Grained Inference of AS Path With a Generative Measurable Process [Paper](https://ieeexplore.ieee.org/abstract/document/10129907/)
<br> *IEEE/ACM Transactions on Networking, 2023* 

- 6Search: A Reinforcement Learning-Based Traceroute Approach for Efficient IPv6 Topology Discovery [Paper](sciencedirect.com/science/article/pii/S1389128623004322) | [Code](https://github.com/ngnnb/6Search/tree/main/code)
<br> *Computer Networks, 2023* 

- ProbInfer: Probability-Based AS Path Inference from Multigraph Perspective [Paper](https://www.sciencedirect.com/science/article/abs/pii/S1389128620302036) 
<br> *Computer Networks, 2020* 

### <span id="fingerprint">Device Fingerprinting</span> 
Device Fingerprinting is the process of constructing unique identifiers—capable of distinguishing device types, vendors, models, or system versions—by collecting and analyzing characteristic information exposed during network communication (e.g., protocol response behaviors, open port status, TLS certificates, HTTP headers, and Operating System signatures). This technology is widely applied in cybersecurity scenarios such as asset identification, anomaly detection, and threat attribution.

- 6CAI: Efficient large-scale IPv6 cellular address identification [Paper](https://www.sciencedirect.com/science/article/abs/pii/S1389128626003245)
<br> *Computer Networks, 2026* 

- 6CNIS: An Efficient IPv6 Cellular Network Identification System [Paper](https://ieeexplore.ieee.org/abstract/document/11143525)
<br> *IWQoS, 2025* 

- Grey Rhino Warning: IPv6 is Becoming Fertile Ground for Reflection Amplification Attacks [Paper](https://arxiv.org/pdf/2506.04768)
<br> *IWQoS, 2025* 

- A Closer Look at IPv6 IP-ID Behavior in the Wild [Paper](https://link.springer.com/chapter/10.1007/978-3-031-85960-1_2)
<br> *PAM, 2025* 

- DGA Domain Embedding with Deep Metric Learning [Paper](https://lab-ant.github.io/Papers/2024/DGAdomain%20embedding%20with%20deep%20metric%20learning.pdf)
<br> *The Computer Journal, 2024* 

- DRL-Tomo: A Deep Reinforcement Learning-Based Approach to Augmented Data Generation for Network Tomography [Paper](https://academic.oup.com/comjnl/article/doi/10.1093/comjnl/bxae064/7717689) | [Code](https://github.com/houchangsheng/DRL-Tomo)
<br> *The Computer Journal, 2024* 

- Detection and Characterization of Network Anomalies in Large-Scale RTT Time Series [Paper](https://lab-ant.github.io/Papers/2021/Detection_and_Characterization_of_Network_Anomalies_in_Large-Scale_RTT_Time_Series.pdf) | [Code](https://github.com/hbn1987/Artt)
<br> *IEEE Transactions on Network and Service Management, 2021* 

### <span id="traffic">Traffic Measurement and Analysis</span> 
Traffic Analysis involves the capture, parsing, and modeling of data packets transmitted across a network to identify network behavioral characteristics. This field primarily covers efficient data acquisition and filtering mechanisms, Deep Packet Inspection (DPI) technologies, encrypted traffic identification methods, and high-efficiency traffic analysis approaches based on Compressed Sensing and data sketching structures.

- Comprehensive Measurement of IPv6 Inbound Source Address Validation Deployment via Global Counter Side-Channel
<br> *IEEE/ACM Transactions on Networking, 2026*

- A Sketch Framework for Fast, Accurate and Fine-Grained Analysis of Application Traffic [Paper](https://lab-ant.github.io/Papers/2024/ASketch%20Framework%20for%20Fast,%20Accurate%20and%20Fine-Grained.pdf) | [Code](https://github.com/houchangsheng/AppSketch)
<br> *The Computer Journal, 2023* 

- DMatrix: Toward Fast and Accurate Queries in Graph Stream [Paper](https://tongqingzhou-nudt.github.io/pubs/2021cn.pdf) | [Code](https://github.com/houchangsheng/DMatrix)
<br> *Computer Networks, 2021* 

- Counter tree: A scalable counter architecture for per-flow traffic measurement [Paper](https://ieeexplore.ieee.org/Xplore/login.jsp?url=%2Fielaam%2F90%2F7900486%2F7748528-aam.pdf)
<br> *IEEE/ACM Transactions on Networking, 2016*
