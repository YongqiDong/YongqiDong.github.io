---
layout: archive
title: "Research Overview"
permalink: /research/
author_profile: true
---

<style>
  .research-nav {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 0.65rem;
    margin: 1.35rem 0 1.6rem;
  }

  @media (min-width: 48em) {
    .research-nav {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  .research-nav .research-nav__link {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr) auto;
    align-items: center;
    gap: 0.65rem;
    padding: 0.65rem 0.75rem;
    border: 1px solid #d5e4e9;
    border-radius: 0.5rem;
    background: #f7fafb;
    color: #233e4c;
    text-decoration: none;
  }

  .research-nav .research-nav__link:hover,
  .research-nav .research-nav__link:focus-visible {
    border-color: #427c8e;
    background: #edf5f7;
  }

  .research-nav .research-nav__link:focus-visible {
    outline: 2px solid #2b687b;
    outline-offset: 3px;
  }

  .research-nav__icon {
    display: grid;
    place-items: center;
    width: 2.15rem;
    height: 2.15rem;
    border-radius: 0.35rem;
    background: #e4eff3;
    color: #276779;
  }

  .research-nav__title,
  .research-nav__detail {
    display: block;
    line-height: 1.35;
  }

  .research-nav__title {
    font-weight: 700;
  }

  .research-nav__detail {
    margin-top: 0.15rem;
    color: #4b606a;
    font-size: 0.78rem;
  }

  .research-nav__arrow {
    color: #276779;
    font-size: 0.7rem;
  }

  .research-section {
    scroll-margin-top: 1rem;
  }

  .research-section ~ .research-section {
    position: relative;
    margin-top: 2rem;
    padding-top: 0.9rem;
    border-top: 2px solid #8eabb7;
  }

  .research-section ~ .research-section::before {
    position: absolute;
    top: -3px;
    left: 0;
    width: 2.25rem;
    border-top: 4px solid #276779;
    border-radius: 2px;
    content: "";
  }

  .research-section .fas {
    margin-right: 0.3em;
    color: #276779;
    font-size: 0.82em;
  }

  .research-paper-title {
    font-size: 1.125em;
  }

  h3.research-paper-title {
    display: list-item;
    list-style: disc outside;
    margin-inline-start: 40px;
  }
</style>

My long-term goal is to use artificial intelligence and interdisciplinary research to address societal challenges shaping a better world, with transportation and mobility as my primary focus. [I view transportation as a way to bridge the gap between where and when people, goods, information, and energy are available and where and when they are needed, i.e., to reconcile the spatiotemporal imbalance in the distribution of matter, information, and energy](https://www.linkedin.com/pulse/future-autonomous-driving-transportation-science-fiction-yongqi-dong/?trackingId=7Vv1ACfy%2Ftudg0Q5UUXfFA%3D%3D). This perspective shapes my research on spatiotemporal intelligence. My recent research endeavours in automated driving focus on how AI systems can model interactions among road users across space and time, anticipate how those interactions may evolve and predict how surrounding road users may respond to different manoeuvres by an automated vehicle, and then use those predictions to guide safer and more socially considerate driving decisions.

<!-- Use native fragment navigation for these links so the theme's Smooth Scroll plugin preserves shareable URLs. -->
<nav class="research-nav" aria-label="Research topics">
  <a class="research-nav__link" href="#recent-research-on-automated-driving" data-ss-opts='{"excludeWithin":[".research-nav"]}'>
    <span class="research-nav__icon" aria-hidden="true"><i class="fas fa-car fa-fw"></i></span>
    <span>
      <span class="research-nav__title">Automated Driving Research Highlights</span>
      <span class="research-nav__detail">World models, trajectory selection, and segmentation</span>
    </span>
    <i class="research-nav__arrow fas fa-chevron-down" aria-hidden="true"></i>
  </a>
  <a class="research-nav__link" href="#deep-learning-for-sensing-and-anomaly-detecting" data-ss-opts='{"excludeWithin":[".research-nav"]}'>
    <span class="research-nav__icon" aria-hidden="true"><i class="fas fa-crosshairs fa-fw"></i></span>
    <span>
      <span class="research-nav__title">Perception &amp; Anomaly Detection</span>
      <span class="research-nav__detail">Lane detection, map quality, and driving anomalies</span>
    </span>
    <i class="research-nav__arrow fas fa-chevron-down" aria-hidden="true"></i>
  </a>
  <a class="research-nav__link" href="#deep-reinforcement-learning-for-controlling-and-decision-making" data-ss-opts='{"excludeWithin":[".research-nav"]}'>
    <span class="research-nav__icon" aria-hidden="true"><i class="fas fa-route fa-fw"></i></span>
    <span>
      <span class="research-nav__title">Risk-Aware Planning &amp; Control</span>
      <span class="research-nav__detail">Risk fields, predictive control, and reinforcement learning</span>
    </span>
    <i class="research-nav__arrow fas fa-chevron-down" aria-hidden="true"></i>
  </a>
  <a class="research-nav__link" href="#big-data-analytics-for-spatial-temporal-pattern-mining-in-shared-mobility" data-ss-opts='{"excludeWithin":[".research-nav"]}'>
    <span class="research-nav__icon" aria-hidden="true"><i class="fas fa-chart-line fa-fw"></i></span>
    <span>
      <span class="research-nav__title">Shared Mobility Analytics</span>
      <span class="research-nav__detail">Ride-hailing, bike-sharing, and travel patterns</span>
    </span>
    <i class="research-nav__arrow fas fa-chevron-down" aria-hidden="true"></i>
  </a>
</nav>

## <i class="fas fa-car fa-fw" aria-hidden="true"></i> Automated Driving Research Highlights
{: #recent-research-on-automated-driving .research-section }

My recent work examines what automated vehicles can learn about a driving scenario, how that information informs trajectory selection, and how we can test which internal features influence their plans and perform corresponding interventions.

### Interpreting Driving World Models with Spatial Block-Sparse Features
{: .research-paper-title }

We developed **Spatial Block-Sparse Featurisers (spatialBSF)** to recover features that extend across neighbouring tokens in a driving world model. The **Ego-centric Attributed Road Scene Graph (EARS-Graph)** links these features to road entities, their states, and their relationships. In NAVSIM experiments with three frozen driving world models, spatialBSF achieved the highest mean activation reconstruction fidelity among the evaluated methods. In two selected SimWAM fitting scenes, targeted feature edits changed the planned trajectories and prevented simulated at-fault collisions.

[arXiv preprint](https://arxiv.org/abs/2611.41523)

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/spatialbsf-overview.png' | relative_url }}">
    <img src="{{ '/images/research/spatialbsf-overview.png' | relative_url }}" alt="SpatialBSF extracts feature blocks associated with a traffic light and a vehicle, alongside a comparison of reconstruction fidelity and semantic readout scores." width="1800" height="491" loading="lazy" decoding="async">
  </a>
  <figcaption>Feature extraction, examples of blocks linked to road entities, and the comparison of reconstruction and semantic readout scores.</figcaption>
</figure>

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/spatialbsf-simwam-interventions.png' | relative_url }}">
    <img src="{{ '/images/research/spatialbsf-simwam-interventions.png' | relative_url }}" alt="Original and edited SimWAM plans in two truck encounters, with visualisations of the edited features and their associations with lane clearance." width="1800" height="677" loading="lazy" decoding="async">
  </a>
  <figcaption>Original and edited plans for two selected SimWAM fitting scenes involving trucks.</figcaption>
</figure>

### RiskWorld: Risk-Aware World Modeling with Flow-Guided Occupancy Evolution for Selective Trajectory Planning in Automated Driving
{: .research-paper-title }

**RiskWorld** fuses driving risk fields and traffic participants’ motion histories with bird’s-eye-view camera features. It predicts how occupancy evolves and reuses a single forecast to evaluate multiple candidate trajectories. The planner changes its initial choice only when the forecast adds risk beyond the current-state reference and an alternative meets the replacement criteria. In open-loop nuScenes experiments, RiskWorld achieved the lowest 3-second collision rate among the compared methods (0.14%).

[arXiv preprint](https://arxiv.org/abs/2609.18442)

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/riskworld-qualitative.png' | relative_url }}">
    <img src="{{ '/images/research/riskworld-qualitative.png' | relative_url }}" alt="NuScenes surround-camera views and selected trajectories, alongside bird’s-eye-view risk maps at the current time, 1.5 seconds, and 3 seconds." width="1800" height="948" loading="lazy" decoding="async">
  </a>
  <figcaption>Trajectory comparisons on nuScenes and an example of how predicted risk evolves around a stationary truck and moving vehicles.</figcaption>
</figure>

<figure style="display: block; margin: 1.25em 0 1.5em; text-align: center;">
  <video controls playsinline preload="none" width="768" height="656" poster="{{ '/images/research/riskworld-forecast-poster.png' | relative_url }}" style="display: block; max-width: 100%; height: auto; margin: 0 auto 0.75em;" aria-label="RiskWorld forecast snapshots at the current time, 1.5 seconds, and 3 seconds">
    <source src="{{ '/images/research/riskworld-forecast.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/images/research/riskworld-forecast.mp4' | relative_url }}">Download the RiskWorld forecast video</a>.
  </video>
  <figcaption>Three snapshots from Figure 2(b) show current risk and predicted risk at 1.5 and 3 seconds in the same nuScenes example.</figcaption>
</figure>

### Residual-Guided Lightweight Reinforcement Learning for Risk-Aware Trajectory Selection with a Frozen World Model
{: .research-paper-title }

This follow-up learns to select trajectories while keeping RiskWorld frozen. During training, proximal policy optimization uses bounded trajectory perturbations to obtain feedback from nearby alternatives. At inference, an **11,725-parameter ranking network** combines learned preferences with predicted risk to choose an original candidate. In open-loop evaluation on the nuScenes validation set, the selector reduced average L2 trajectory error by **3.99%** relative to RiskWorld.

[arXiv preprint](https://arxiv.org/abs/2611.22998)

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/residual-guided-rl-architecture.png' | relative_url }}">
    <img src="{{ '/images/research/residual-guided-rl-architecture.png' | relative_url }}" alt="Four panels show frozen RiskWorld features, the trajectory ranking network, residual-guided PPO training, and risk-aware selection from the original candidate bank." width="1600" height="1201" loading="lazy" decoding="async">
  </a>
  <figcaption>Bounded perturbations provide feedback during training. At inference, the ranker scores the original trajectory candidates using learned preferences and predicted risk.</figcaption>
</figure>

### Semantic Prism: Generative Segmentation with an Explicit Semantic-Image Interface
{: .research-paper-title }

**Semantic Prism** converts a generated colour image into pixel-level road-scene labels using a fixed set of class colours. **Hierarchical Generator Evidence Alignment (HGEA)** then refines the segmentation using visual features from several layers of the generator. Semantic Prism achieved **72.07% mean IoU** on Cityscapes validation. On ACDC, without adapting the segmentation model to the target domain, **Contextual Interface Hierarchy Disagreement (C-IHD)** improved the area under the precision–recall curve for pixel-error detection from **0.6580 to 0.7557**.

[arXiv preprint](https://arxiv.org/abs/2608.11537)

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/semantic-prism-cityscapes.png' | relative_url }}">
    <img src="{{ '/images/research/semantic-prism-cityscapes.png' | relative_url }}" alt="Two Cityscapes examples show the input image, generated semantic RGB image, direct decoding, the refined Semantic Prism result, and ground truth." width="1900" height="408" loading="lazy" decoding="async">
  </a>
  <figcaption>Cityscapes examples compare the generated semantic image, direct class-colour decoding, and the refined result against ground truth.</figcaption>
</figure>

<figure style="display: block; margin: 1.25em 0 1.5em;">
  <a href="{{ '/images/research/semantic-prism-adverse-weather.png' | relative_url }}">
    <img src="{{ '/images/research/semantic-prism-adverse-weather.png' | relative_url }}" alt="ACDC examples under fog, night, rain, and snow show ground truth, predicted segmentation, pixel errors, and corresponding uncertainty maps." width="1800" height="891" loading="lazy" decoding="async">
  </a>
  <figcaption>Segmentation results, observed errors, and pixel-error scores on ACDC under fog, night, rain, and snow.</figcaption>
</figure>

<br/>

## <i class="fas fa-crosshairs fa-fw" aria-hidden="true"></i> Perception &amp; Anomaly Detection
{: #deep-learning-for-sensing-and-anomaly-detecting .research-section }
**Sensing---Lane Detection as the Case Study**
- **_Objective_**: To develop robust spatial-temporal neural network models to tackle lane detection in challenging scenes
- **_Delivery_**: **Three** research papers, **one patent**, and **one software registration**

* <strong class="research-paper-title">A Hybrid Spatial-temporal Deep Learning Architecture for Lane Detection</strong> ([Published in CACIE](https://doi.org/10.1111/mice.12829))
<div style="text-align: center;">
<img src="{{ '/images/CACIE-ST-NN.png' | relative_url }}" alt="Architecture of the hybrid spatial-temporal lane-detection model" width="909" loading="lazy" decoding="async"><br/>
The architecture of the proposed hybrid spatial-temporal sequence-to-one spatial-temporal neural network model
</div>
<br/>

<div style="text-align: center;">
<video controls loop playsinline preload="none" width="599" height="299" style="display: block; max-width: 100%; height: auto; margin: 0 auto 0.75em;" aria-label="Lane detection results on the tvtLANE dataset">
  <source src="{{ '/video/NormalSCNN_UNe.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/video/NormalSCNN_UNe.mp4' | relative_url }}">Download the demo video</a>.
</video>
Lane detection results testing on the tvtLANE dataset
</div>


* <strong class="research-paper-title">Sequential Neural Network Model with Spatial-Temporal Attention Mechanism for Robust Lane Detection Using Multi Continuous Image Frames</strong> (Presented at TRB 2023, [preprint](https://doi.org/10.2139/ssrn.4273506))

<div style="text-align: center;">
<img src="{{ '/images/TRC-ST-Att-VVV369.png' | relative_url }}" alt="Architecture of the spatial-temporal attention model for lane detection" width="909" loading="lazy" decoding="async"><br/>
The architecture of the proposed sequential neural network model with spatial-temporal attention mechanism
</div>
<br/>

<div style="text-align: center;">
<img src="{{ '/images/LLAMAS.png' | relative_url }}" alt="Lane-detection predictions on the LLAMAS dataset" width="909" loading="lazy" decoding="async"><br/>
Lane detection results testing on the LLAMAS dataset <br/>
</div>

<div style="text-align: right;">
<img src="{{ '/images/tvtLANE-Challenging.png' | relative_url }}" alt="Lane-detection predictions across twelve challenging tvtLANE situations" width="909" loading="lazy" decoding="async"><br/>
</div>
<div style="text-align: center;">
Lane detection results testing on tvtLANE test set #2 (12 challenging situations)<br/>
</div>
<br/>

* <strong class="research-paper-title">Robust Lane Detection through Self Pre-training with Masked Sequential Autoencoders and Fine-tuning with Customized PolyLoss</strong> ([Published in IEEE-T-ITS](https://doi.org/10.1109/TITS.2023.3305015) and [presented at TRB 2023](https://research.tudelft.nl/en/publications/robust-lane-detection-through-self-pre-training-with-masked-seque))
<div style="text-align: center;">
<img src="{{ '/images/Self-PreSMAE.png' | relative_url }}" alt="Three-phase pipeline for self-pre-training and fine-tuning a lane detector" width="909" loading="lazy" decoding="async"><br/>
The framework of the proposed three-phase pipeline
</div>
<br/>

<div style="text-align: center;">
<img src="{{ '/images/normal_result1.jpg' | relative_url }}" alt="Lane-detection predictions on the TuSimple dataset" width="909" loading="lazy" decoding="async"><br/>
<a href="https://youtu.be/p10oaCRmst0">Lane detection results testing on TUSimple dataset </a>
</div>
<br/>

**Anomaly Detection**

* <strong class="research-paper-title">Intelligent Anomaly Detection for Lane Rendering Using Transformer with Self-Supervised Pre-Training and Customized Fine-Tuning</strong> ([Published in TRR](https://doi.org/10.1177/03611981251333341); Accepted by TRB2024 and CICTP 2023 for presentation)<br/>
  - Objective: To efficiently detect whether there are defects in the rendered generated map data for navigation
  - Developed and implemented a 4-phase pipeline incorporating data pre-processing, self-supervised pre-training with the masked image modelling (MiM) method, customized fine-tuning with cross-entropy loss (or its variants), and post-processing
<div style="text-align: center;">
<img src="{{ '/images/LanerenderingAnomalies.png' | relative_url }}" alt="Seven types of lane-rendering anomalies" width="909" loading="lazy" decoding="async"><br/>
Seven types of anomalies<br/><br/>

<img src="{{ '/images/UM.png' | relative_url }}" alt="Uniform Masking pipeline for lane-rendering images" width="863" loading="lazy" decoding="async"><br/>
The illustration of the Uniform Masking method pipeline for MiM of lane rendering images<br/><br/>

<img src="{{ '/images/BEiT.png' | relative_url }}" alt="BEiT masked image modelling pipeline for lane-rendering images" width="909" loading="lazy" decoding="async"><br/>
The illustration of the BEiT method pipeline for MiM of lane rendering images<br/><br/>

<img src="{{ '/images/LRAnomalyResults.png' | relative_url }}" alt="Lane-rendering anomaly detection results across evaluation metrics" width="909" loading="lazy" decoding="async"><br/>
The model performance regarding different metrics<br/><br/>
</div>

* <strong class="research-paper-title">Data-driven Semi-supervised Machine Learning with Safety Indicators for Abnormal Driving Behavior Detection</strong> ([Published in TRR](https://doi.org/10.1177/03611981241306752); Accepted by and presented at TRB2024)<br/>
  - Objective: To efficiently detect abnormal driving behaviour using semi-supervised ML with partly labelled data
  - Developed a Hierarchical Extreme Learning Machines (HELM) based semi-supervised ML method
  - Introduced and verified Surrogate Safety Measures (SSMs) （2D-TTC) as the prominent input features for enhancing the detection performance
<div style="text-align: center;">
<img src="{{ '/images/HELM.png' | relative_url }}" alt="Hierarchical Extreme Learning Machines framework for abnormal driving behaviour detection" width="909" loading="lazy" decoding="async"><br/>
The framework of HELM-based semi-supervised machine learning method<br/><br/>

<img src="{{ '/images/DrivingAnomalyResults.png' | relative_url }}" alt="Abnormal-driving detection performance across settings" width="909" loading="lazy" decoding="async"><br/>
Comparison model performance results under different settings<br/><br/>

</div>


* <strong class="research-paper-title">Comparative Study on Supervised versus Semi-supervised Machine Learning for Anomaly Detection of In-vehicle CAN Network</strong> ([Published in ITSC 2022](https://doi.org/10.1109/ITSC55140.2022.9922235), [Recorded Video Presentation](https://youtu.be/melrgznLXP0))
<div style="text-align: center;">
<img src="{{ '/images/DAE_Semi_ML_Framework.jpg' | relative_url }}" alt="Deep autoencoder-based semi-supervised anomaly detection framework" width="809" loading="lazy" decoding="async"><br/>
Framework of deep autoencoder based semi-supervised method<br/><br/>
<img src="{{ '/images/CAN_AnomalyDetectionResults.png' | relative_url }}" alt="Comparison of in-vehicle CAN anomaly detection results" width="809" loading="lazy" decoding="async"><br/>
CAN Bus data anomaly detection results: model performance comparison
</div>


<br/>

## <i class="fas fa-route fa-fw" aria-hidden="true"></i> Risk-Aware Planning &amp; Control
{: #deep-reinforcement-learning-for-controlling-and-decision-making .research-section }

* <strong class="research-paper-title">Toward Developing Socially Compliant Automated Vehicles: Advances, Expert Insights, and a Conceptual Framework</strong> ([Published in Communications in Transportation Research](https://doi.org/10.1016/j.commtr.2025.100207), presented at MFTS 2022)

* <strong class="research-paper-title">Social-aware Planning and Control for Automated Vehicles based on Driving Risk Field and Model Predictive Contouring Control: Driving through Roundabouts as a Case Study</strong> ([Published in IEEE SMC 2023](https://doi.org/10.1109/SMC53992.2023.10394462), [Demo video](https://youtu.be/XLpwgmsyg_M))
<div style="text-align: center;">
<video controls loop playsinline preload="none" width="936" height="521" style="display: block; max-width: 100%; height: auto; margin: 0 auto 0.75em;" aria-label="Social-aware planning and control through a roundabout">
  <source src="{{ '/video/SupplementaryVideo-SMCSocialAwareDrivingThroughRoundabout.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/video/SupplementaryVideo-SMCSocialAwareDrivingThroughRoundabout.mp4' | relative_url }}">Download the demo video</a>.
</video>
Social-aware Planning and Control for Automated Vehicles based on DRF-SVO-MPCC
</div>

* <strong class="research-paper-title">Comprehensive Training and Evaluation on Deep Reinforcement Learning for Automated Driving in Various Simulated Driving Maneuvers</strong> ([Published in _the 26th IEEE International Conference on Intelligent Transportation Systems_, ITSC 2023](https://doi.org/10.1109/ITSC57777.2023.10422159))
<div style="text-align: center;">
<img src="{{ '/images/DRL-Comparison.png' | relative_url }}" alt="Markov decision process framework for deep reinforcement learning in automated driving" width="909" loading="lazy" decoding="async"><br/>
Illustration of the DRL MDP system framework
</div>
<br/>

* <strong class="research-paper-title">Safe, Efficient, Comfort, and Energy-Saving Automated Driving Through Roundabout Based on Deep Reinforcement Learning</strong> ([Published in _the 26th IEEE International Conference on Intelligent Transportation Systems_, ITSC 2023](https://doi.org/10.1109/ITSC57777.2023.10422488))
<div style="text-align: center;">
<img src="{{ '/images/DRL-Roundabout.png' | relative_url }}" alt="Deep reinforcement learning architecture for driving through roundabouts" width="909" loading="lazy" decoding="async"><br/>
The overall architecture of DRL for automated driving through roundabouts
</div>

<br/>

## <i class="fas fa-chart-line fa-fw" aria-hidden="true"></i> Shared Mobility Analytics
{: #big-data-analytics-for-spatial-temporal-pattern-mining-in-shared-mobility .research-section }

* <strong class="research-paper-title">An Empirical Study on Travel Patterns of Internet Based Ride-Sharing</strong> ([Published in TR_C](https://doi.org/10.1016/j.trc.2017.10.022))<br/>
  - On-demand ride-sharing is quite different from taxi<br/>
  - In Beijing, on the macrocosmic level, on-demand ride-sharing mainly serves as an approach for home-work commuting<br/>
  - Internet-based on-demand ride-sharing drivers intend to make longer trips than taxis, and detour further to pick up passengers than hitchhike drivers<br/>
**Regarding Individual Behavior Patterns of Ride-sharing Drivers**
    - Two different categories are identified: the home-work commuting drivers and the random commuting drivers;
    - Counterintuitively, the home-work commuting ones account for only a small part of the total drivers
    - There is a high probability of being classified into the home-work commuting category when fewer trips are served by the specific driver
    - Results support and are in line with policy-making

<div style="text-align: center;">
<img src="{{ '/images/taxi_pickup.gif' | relative_url }}" alt="Animation of taxi pick-up patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle;" loading="lazy" decoding="async"> <img src="{{ '/images/Ridesharing_pick.gif' | relative_url }}" alt="Animation of ride-sharing pick-up patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle;" loading="lazy" decoding="async"> <img src="{{ '/images/fastcarpick.gif' | relative_url }}" alt="Animation of fast car pick-up patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle;" loading="lazy" decoding="async"><br/>
<img src="{{ '/images/taxi_drop.gif' | relative_url }}" alt="Animation of taxi drop-off patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle; margin-top: 6px;" loading="lazy" decoding="async"> <img src="{{ '/images/Ridesharing_drop.gif' | relative_url }}" alt="Animation of ride-sharing drop-off patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle; margin-top: 6px;" loading="lazy" decoding="async"> <img src="{{ '/images/fastcardrop.gif' | relative_url }}" alt="Animation of fast car drop-off patterns" width="309" height="309" style="width: 32%; height: auto; vertical-align: middle; margin-top: 6px;" loading="lazy" decoding="async"><br/>
Dynamic spatial-temporal service patterns
</div>
<br/>

* <strong class="research-paper-title">Revealing Travel Patterns of Sharing-bikes in a Spatial-temporal Manner using Non-negative Matrix Factorization Method</strong> ([Published in CICTP 2018](https://doi.org/10.1061/9780784481523.165))<br/>
  - Sharing bikes provide short-distance travel services around subway stations with three peaks<br/>
  - Bike-sharing could be expressed by three (or five) basis collective patterns which differ from ride-sharing of two collective patterns<br/>
  - The NMF method is more appropriate than PCA in extracting spatial-temporal patterns in transportation research

<div style="text-align: center;">
<img src="{{ '/images/BikeSharing.png' | relative_url }}" alt="Collective bike-sharing patterns found by non-negative matrix factorisation" width="809" loading="lazy" decoding="async"><br/>
Extracted basis collective patterns of bike-sharing by non-negative matrix factorization<br/>
</div>


<br/>
<script type='text/javascript' id='clustrmaps' src='https://cdn.clustrmaps.com/map_v2.js?cl=ffffff&w=698&t=tt&d=linXdGUW0uzldsSGTUU1wkce_m9BE5xmEZBiDgTGM9w'></script>
