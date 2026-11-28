<style>
.title-block { text-align: center; margin-bottom: 1.5em; }
.title-block .small { font-size: 0.9em; line-height: 1.4; }
.title-block .medium { font-size: 1.05em; margin: 0.8em 0; }
.title-block .large { font-size: 1.1em; font-weight: 600; text-transform: uppercase; }
.sign-off { margin: 2em 0; }
.sign-off .label { font-weight: 600; margin-bottom: 0.4em; }
.sign-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 0.4em;
}
.sign-row .role { white-space: nowrap; }
.sign-row .sign {
  flex: 0 0 auto;
  border-bottom: 1px solid #333;
  min-width: 120px;
  text-align: center;
  padding: 0 8px;
  font-size: 0.95em;
}
.sign-role { line-height: 1.3; margin-bottom: 1.1em; }
.sign-role .role-title { font-size: 0.9em; color: #444; }
.city-year { text-align: center; margin-top: 3em; }
</style>

<div class="title-block">
  <div class="small">
    MINISTRY OF EDUCATION AND SCIENCE OF THE RUSSIAN FEDERATION<br>
    Federal State Autonomous Educational Institution<br>
    of Higher Education<br>
    &laquo;National Research Lobachevsky State University<br>
    of Nizhny Novgorod&raquo;<br>
    Faculty of Radiophysics<br>
    Department of Oscillation Theory and Automatic Control
  </div>
  <div class="medium">Field of Study &laquo;Bioinformatics&raquo;</div>
  <div class="large">RESEARCH REPORT</div>
  <div class="large" style="margin-top: 1em;">
    Optimization of Motor Imagery Prediction Methods<br>
    in a Brain-Computer Interface
  </div>
</div>

<div class="sign-off">
  <div class="label">Approved for defense:</div>

  <div class="sign-role">
    <div class="sign-row">
      <span class="role">Scientific Supervisor,</span>
      <span class="sign">Mishchenko M.A.</span>
    </div>
    <div class="role-title">Senior Lecturer<br>Ph.D. in Physics and Mathematics</div>
  </div>

  <div class="sign-role">
    <div class="sign-row">
      <span class="role">Scientific Consultant,</span>
      <span class="sign">Gordleeva S.Yu.</span>
    </div>
    <div class="role-title">Head of the Laboratory of Mathematical<br>Modeling in Neuroscience<br>Ph.D. in Physics and Mathematics</div>
  </div>

  <div class="sign-role">
    <div class="sign-row">
      <span class="role">Master's Student, Year 1,</span>
      <span class="sign">Mikheev E.V.</span>
    </div>
  </div>
</div>

<div class="city-year">Nizhny Novgorod<br>2017</div>


### Contents

<style>
.toc { width: 100%; font-size: 0.95em; }
.toc-row { display: flex; align-items: baseline; line-height: 1.9; }
.toc-row.lvl1 { margin-left: 1.5em; }
.toc-row.lvl2 { margin-left: 3em; }
.toc-num { white-space: nowrap; }
.toc-title {
  flex: 1 1 auto;
  margin: 0 6px;
  border-bottom: 1px dotted #999;
  height: 1em;
}
.toc-page { white-space: nowrap; text-align: right; }
</style>

<div class="toc">
<div class="toc-row"><span class="toc-num">1. Introduction</span><span class="toc-title"></span><span class="toc-page">3</span></div>
<div class="toc-row"><span class="toc-num">2. Physiology of Electrical Activity</span><span class="toc-title"></span><span class="toc-page">3</span></div>
<div class="toc-row lvl1"><span class="toc-num">2.1. Potential Generation</span><span class="toc-title"></span><span class="toc-page">3</span></div>
<div class="toc-row lvl1"><span class="toc-num">2.2. Brain Rhythms</span><span class="toc-title"></span><span class="toc-page">4</span></div>
<div class="toc-row lvl1"><span class="toc-num">2.3. Mirror Neuron System</span><span class="toc-title"></span><span class="toc-page">6</span></div>
<div class="toc-row lvl1"><span class="toc-num">2.4. Application in BCI</span><span class="toc-title"></span><span class="toc-page">6</span></div>
<div class="toc-row"><span class="toc-num">3. BCI Implementation Strategies</span><span class="toc-title"></span><span class="toc-page">7</span></div>
<div class="toc-row lvl1"><span class="toc-num">3.1. Measurement Organization</span><span class="toc-title"></span><span class="toc-page">7</span></div>
<div class="toc-row lvl1"><span class="toc-num">3.2. Data Acquisition Methods</span><span class="toc-title"></span><span class="toc-page">8</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.2.1. Asynchronous: Continuous EEG</span><span class="toc-title"></span><span class="toc-page">8</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.2.2. Synchronous: "Motor Imagery"</span><span class="toc-title"></span><span class="toc-page">9</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.2.3. Synchronous: Event-Related Potential</span><span class="toc-title"></span><span class="toc-page">9</span></div>
<div class="toc-row lvl1"><span class="toc-num">3.3. Data Preprocessing</span><span class="toc-title"></span><span class="toc-page">10</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.3.1. Artifact Removal</span><span class="toc-title"></span><span class="toc-page">10</span></div>
<div class="toc-row lvl1"><span class="toc-num">3.4. Information Extraction from the Signal</span><span class="toc-title"></span><span class="toc-page">13</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.4.1. ICA Independent Component Analysis</span><span class="toc-title"></span><span class="toc-page">14</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.4.2. PCA Principal Component Analysis</span><span class="toc-title"></span><span class="toc-page">14</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.4.3. CSP Common Spatial Patterns</span><span class="toc-title"></span><span class="toc-page">15</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.4.4. Covariance Matrix Comparison in Riemannian Space</span><span class="toc-title"></span><span class="toc-page">17</span></div>
<div class="toc-row lvl1"><span class="toc-num">3.5. Classification Algorithms</span><span class="toc-title"></span><span class="toc-page">19</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.1. LDA Fisher's Linear Discriminant Analysis</span><span class="toc-title"></span><span class="toc-page">19</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.2. Naive Bayes Classifier</span><span class="toc-title"></span><span class="toc-page">20</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.3. k-Nearest Neighbors Method</span><span class="toc-title"></span><span class="toc-page">22</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.4. Decision Tree Method</span><span class="toc-title"></span><span class="toc-page">23</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.5. Support Vector Machine SVM</span><span class="toc-title"></span><span class="toc-page">25</span></div>
<div class="toc-row lvl2"><span class="toc-num">3.5.6. Multilayer Perceptron</span><span class="toc-title"></span><span class="toc-page">26</span></div>
<div class="toc-row"><span class="toc-num">4. Optimization of Asynchronous BCI Models</span><span class="toc-title"></span><span class="toc-page">27</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.1. Problem Statement</span><span class="toc-title"></span><span class="toc-page">27</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.2. Selected Experimental Interface</span><span class="toc-title"></span><span class="toc-page">27</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.3. Computational Software</span><span class="toc-title"></span><span class="toc-page">29</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.4. Optimization of Asynchronous BCI Models</span><span class="toc-title"></span><span class="toc-page">30</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.1. Recording of Experimental Data</span><span class="toc-title"></span><span class="toc-page">30</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.2. Formation of Experimental Data</span><span class="toc-title"></span><span class="toc-page">30</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.3. Data Preprocessing</span><span class="toc-title"></span><span class="toc-page">32</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.4. Selection of Decoding Strategy</span><span class="toc-title"></span><span class="toc-page">34</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.5. Selection of Classifiers</span><span class="toc-title"></span><span class="toc-page">35</span></div>
<div class="toc-row lvl2"><span class="toc-num">4.4.6. Batch Analysis of Experimental Data</span><span class="toc-title"></span><span class="toc-page">35</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.5. Reproduction of the Experiment</span><span class="toc-title"></span><span class="toc-page">37</span></div>
<div class="toc-row lvl1"><span class="toc-num">4.6. Conclusions</span><span class="toc-title"></span><span class="toc-page">38</span></div>
<div class="toc-row lvl1"><span class="toc-num">References</span><span class="toc-title"></span><span class="toc-page">38</span></div>
</div>

### 1 Introduction
Electroencephalography (EEG) is a method of electrophysiological monitoring for recording the electrical activity of the brain. This non-invasive method involves placing electrodes along the scalp (skull). EEG measures voltage fluctuations resulting from ionic current flows within the neurons of the brain. In clinical contexts, EEG refers to the recording of the brain's spontaneous electrical activity over a period of time [1] via several electrodes placed on the head. Diagnostic applications generally focus on the spectral content of EEG, i.e., the type of neural oscillations (commonly called "brain waves") that can be observed in EEG signals.

Brain-computer interfaces (BCI) are systems that allow information exchange between the brain and a computing device. BCI is an actively developing technology that, it is believed, will enable solving many applied tasks as it develops:

- Medicine &mdash; controlling devices will help paralyzed people, people with motor impairments, and people with missing limbs.
- Household &mdash; will also improve comfort by allowing people to control household appliances interactively and without additional physical effort.
- Recreational purposes &mdash; building control systems in computer games, augmented and virtual reality.

### 2 Physiology of Electrical Activity
#### 2.1 Potential Generation
The brain's electrical charge is maintained by billions of neurons [2]. Neurons are electrically charged (or "polarized") by membrane transport proteins that pump ions across their membranes. Neurons constantly exchange ions with the extracellular environment, for example, to maintain the resting potential and propagate action potentials. Ions of like charge repel each other, and when many ions are pushed out of many neurons simultaneously, they can push their neighbors, who push their neighbors, and so on, creating a wave. This process is known as volume conduction. When the wave of ions reaches the electrodes on the scalp, they can push or pull electrons on the metal in the electrodes. Since metal easily conducts electron repulsion and attraction, the voltage difference between any two electrodes can be measured by a voltmeter. Recording these voltages over time gives us the EEG. [3]
The electrical potential generated by a single neuron is too small to be picked up by EEG, [4] therefore, EEG activity always reflects the synchronous summation of activity from thousands or millions of neurons with a similar spatial orientation. If the cells do not have a similar spatial orientation, their ions do not line up and create waves to be detected. Pyramidal neurons of the cortex are thought to produce the EEG signal because they are well-aligned and fire together. Because voltage fields fall off with the square of the distance, activity from deep sources is more difficult to detect than currents near the skull. [5]

#### 2.2 Brain Rhythms
Scalar EEG activity shows oscillations at various frequencies. Some of these oscillations have characteristic frequency ranges, spatial distributions, and are associated with different states of brain functioning (e.g., waking and various stages of sleep). These oscillations represent synchronized activity over a network of neurons.

<img style="height:300px;" src= "./img/02.png"/>

<img style="height:200px; float:right" src="img/03.png"/>

Most of the brain signal observed in scalp EEG is in the range of 1-20 Hz (activity below or above this range is likely to be artifactual under standard clinical recording methods). Signal waveforms are subdivided into bandwidths known as alpha, beta, theta, and delta to denote the majority of EEG used in clinical practice [6].

Table 1 &mdash; Classification of Brain Rhythms

Band  | Hz   | Localization  | Activity
---     | ---  | --- | --- |
Delta  |  < 4 |  Anterior in adults, posterior in children; High-amplitude waves |  Slow-wave sleep
Theta    | 4-7  | Found in task-irrelevant locations | REM sleep, drowsiness, inhibition
Alpha   | 8-15 | Posterior regions of the head, bilaterally, higher amplitude on the dominant side. Central areas (c3-c4) at rest | Relaxation
Beta    | 16-31| Bilateral, symmetric distribution, most prominent anteriorly; Low-amplitude waves | Active thinking, concentration, high readiness, anxiety
Gamma   | >32  | Somatosensory cortex | Sensory processing, sound, vision
Mu      | 8-12 | Sensorimotor cortex| Resting state of motor neurons|

<img src="img/06.png"/>

- Alpha is a frequency range from 7 Hz to 14 Hz. A rhythm seen in the posterior regions of the head bilaterally, with increased amplitude on the dominant side. It appears with eye closure and relaxation, and attenuates with eye opening or mental effort.

- Mu is a sensorimotor rhythm. In addition to the posterior basic rhythm, there are other normal alpha rhythms, such as the mu rhythm (alpha activity in the contralateral sensory and motor cortical areas) that appears when the limbs are at rest; and the "third rhythm" (alpha activity in the temporal or frontal lobes). [7][8]

#### 2.3 Mirror Neuron System
The mirror neuron system was discovered in the 1990s in macaques [9]. During the studies, neurons were found that fired when the macaques performed simple tasks, as well as when the macaques observed someone else performing the same simple tasks [10]. This suggests that these neurons play an important role in the brain's processing of others' movements without physically repeating them. These neurons are called mirror neurons, and they form the mirror neuron system. The mu rhythm is suppressed when these neurons are activated. Thanks to this phenomenon, scientists can study the activity of mirror neurons in humans [11]. There is evidence in favor of mirror neurons existing both in humans and in non-human primates. Mirror neurons in humans are presumably located in the right lateral occipitotemporal gyrus, the left inferior parietal lobule, the right anterior parietal lobule, and the left inferior frontal gyrus [9][12][13]. Some researchers believe that mu rhythm suppression may be a consequence of mirror neuron activity and represents a high-level integrative processing of mirror neuron system activity [14][15][16][17]. Studies in monkeys (using invasive recording methods) and humans (using EEG and fMRI) have shown that mirror neurons fire not only during motor activity but also respond to intention [18].

#### 2.4 Application in BCI
One type of BCI is an interface that uses event-related desynchronization of the mu rhythm to control a computer [19]. This method of monitoring brain activity is based on the fact that when a group of neurons is at rest, they tend to fire synchronously. If the BCI operator mentally imagines a movement ("event"), desynchronization will occur (related to the "event"). Neurons that previously fired synchronously will acquire their individual, dissimilar firing patterns. This will lead to a decrease in the amplitude of the recorded signal, which can be detected and analyzed using a computer. Operators of such BCIs are trained to visualize movements of the feet, hands, and/or tongue. These body parts have projection zones in the cerebral cortex that are distant from each other and are therefore easiest to distinguish based on electroencephalogram (EEG) or electrocorticogram (ECoG) recordings from electrodes placed over the motor cortex [18][20]. Event-related desynchronization can be used together with other methods of monitoring the brain's electrical activity, allowing the creation of hybrid BCIs that often turn out to be more effective than BCIs using only one monitoring method [18][20].

### 3 BCI Implementation Strategies

#### 3.1 Measurement Organization
EEG recording is obtained by placing electrodes on the scalp using a conductive gel or paste, usually after preparing the scalp area by light abrasion to reduce impedance due to dead skin cells. Many systems typically use electrodes, each of which is attached to an individual wire. Some systems use caps or nets into which electrodes are embedded; this is particularly common when high-density electrode arrays are required.
Electrode locations and names are specified by the International 10-20 system [23] for most clinical and research applications (except when high-density arrays are used). This system ensures that electrode names are consistent across all laboratories. Most clinical applications use 19 recording electrodes (plus ground and reference electrodes). [24] Additional electrodes can be added to the standard setup when clinical or research applications require enhanced spatial resolution for a specific brain region. High-density arrays (typically via a cap or net) can contain up to 256 electrodes, distributed more or less uniformly around the head.
Each electrode is connected to one input of a differential amplifier (one amplifier per pair of electrodes); a common reference electrode of the system is connected to the other input of each differential amplifier. These amplifiers amplify the voltage between the active electrode and the reference (typically 1000-100000 times, or 60-100 dB of voltage gain). The amplified signal is digitized via an analog-to-digital converter after passing through an anti-aliasing filter. Analog-to-digital sampling typically occurs at 256-512 Hz in clinical scalp EEG; sampling rates of up to 20 kHz are used in some research applications.
During the recording, a number of activation procedures may be used. These procedures may elicit normal or abnormal EEG activity that might otherwise not be seen. These procedures include hyperventilation, photic stimulation (with flashing light), eye closure, mental activity, sleep, and sleep deprivation. During (inpatient) epilepsy monitoring, the patient's typical seizure medications may be withdrawn.
The digital EEG signal is stored electronically and can be filtered for display. Typical settings for the high-pass filter and low-pass filter are 0.5-1 Hz and 35-70 Hz, respectively. The high-pass filter typically filters out slow artifacts such as electrogalvanic signals and movement artifact, whereas the low-pass filter filters out high-frequency artifacts such as electromyographic signals. An additional notch filter is typically used to remove artifacts from electrical power lines (60 Hz in the US and 50 Hz in many other countries). [25]
As part of the evaluation of epilepsy surgery, it may be necessary to place electrodes near the brain surface under the dura mater. This is achieved using a burr hole or craniotomy. This procedure has various names such as "electrocorticography (ECoG)", "intracranial EEG (I-EEG)", or "subdural EEG (SD-EEG)". Depth electrodes can also be placed in brain structures such as the amygdala or hippocampus, structures that are common epileptic foci and cannot be "seen clearly" with scalp EEG. The electrocorticographic signal is processed in the same way as digital scalp EEG (see above), with a few caveats. ECoG is typically recorded at a higher sampling rate than scalp EEG due to the requirements of the Nyquist theorem &mdash; the subdural signal consists of a higher prevalence of high-frequency components. In addition, many of the artifacts affecting scalp EEG do not affect ECoG, so display filtering is often not required.
A typical adult human EEG signal is approximately 10 µV to 100 µV when measured from the scalp [26] and about 10-20 mV when measured from subdural electrodes.
Since the EEG voltage signal is the difference between the voltages at two electrodes, the display of the EEG for the reading encephalograph may be set up in one of several ways. The representation of the EEG channels is called a montage.

#### 3.2 Data Acquisition Methods
#### 3.2.1 Asynchronous: Continuous EEG
Continuous or spontaneous EEG (i.e., a signal that can be viewed directly during recording) may be useful in clinical settings, e.g., for diagnosing epilepsy or tumors, predicting epileptic seizures, detecting abnormal brain states, or classifying sleep stages. Studying more specific perceptual or cognitive processes requires more complex data processing, e.g., averaging the signal over many trials.

#### 3.2.2 Synchronous: "Motor Imagery"
<img style="height:300px; float:right" src="./img/07.png"/>
"Motor imagery" involves imagining movements of various body parts, leading to activation of the sensorimotor cortex, which modulates sensorimotor oscillations in the EEG. These can be detected by the BCI to determine the user's intent. To obtain information about the type of motor activity, it is usually necessary to undergo several training sessions before an acceptable level of BCI quality is achieved. Training can take several hours over several days before users can consistently use the technique with acceptable levels of accuracy. During training, to determine whether it was performed successfully, quality analysis should be carried out by detecting the presence of desynchronization on each signal from each electrode.

#### 3.2.3 Synchronous: Event-Related Potential
An event-related potential (ERP) is a measured brain response that is the direct result of a specific sensory, cognitive, or motor event. [21] More formally, it is any stereotyped electrophysiological response to a stimulus. It is a synchronous method, since it is directly linked to the moment of stimulus presentation.
The resulting "event-related potentials" are characterized by a number of wave features or "components" in their time course that are differentially expressed at different recording sites on the head. They are classified according to their polarity (positive/negative) at specific recording sites of activity and the typical latency of their occurrence (e.g., N100 refers to a negative potential at around 100 ms, similarly for P300, N400, etc.).

<img style="height:300px; float:right" src="./img/01.png"/>

The amplitude and structure of these components can be interpreted as dependent variables that differ in their dependence on the task being performed, stimulus parameters, degree of attention, etc. The EEG reflects thousands of simultaneously ongoing brain processes. This means that the brain's response to a single stimulus or event of interest is usually not visible in a single-trial EEG recording. To see the brain's response to a stimulus, the experimenter must conduct many trials and average the results together, causing random brain activity to be averaged out and the relevant waveform, called the ERP, to remain.

#### 3.3 Data Preprocessing
#### 3.3.1 Artifact Removal

Artifacts present in the raw signal are various constant or periodic parasitic signal sequences, such as:

  - Electromagnetic interference &mdash; fluorescent lamps, background from instruments, background from electrical networks. Such interference is usually present in the frequency domain outside the information-bearing biosignals, so cutoff filters at the upper and lower boundaries are typically applied.
  - Biosignal artifacts &mdash; eye blinks (EOG), myographic signals (EMG), cardiac signals (EKG); in such cases, the signals often lie within the informative ranges of biosignals, so the task of removing such information is less trivial.

  There are several approaches for removing biosignal artifacts.

  - The first approach is training control and is used for exclusion (EOG, EMG), when the respondent ensures the absence of blinking and muscle movement during the recording of training activity.
  - The second approach is averaging for the synchronous method: From an engineering standpoint, the signal-to-noise ratio (SNR) of recorded ERPs can be determined. The reason that averaging increases the SNR of recorded ERPs (making them distinguishable and interpretable) has a simple mathematical explanation, provided that some simplifying assumptions are made. These assumptions are:
    1) The signal of interest consists of a sequence of time-locked ERP epochs with invariant latency and shape.
    2) The noise can be approximated by a Gaussian distribution with variance $\sigma^2$, which is uncorrelated between trials and not time-locked to the event (this assumption can be easily violated, for example, when the subject makes small tongue movements or mentally counts something).
    Defining $k$ as the trial number and $t$ as the time elapsed since event $k$, each recorded trial can be written as $x(t,k) = s(t) + n(t,k)$ where $s(t)$ is the signal and $n(t,k)$ is the noise (note that under the above assumptions the signal does not depend on the specific trial, while the noise does).
    The average over $N$ trials:
    $$\bar{x}(t) = \frac{1}{N} \sum_{k=1}^{N} x(t,k) = s(t) + \frac{1}{N} \sum_{k=1}^{N} n(t,k)$$
    The expected value of $\bar{x}(t)$ is (as expected) the signal itself, $E[\bar{x}(t)] = s(t)$.
    Its variance is:
    $$
    \begin{aligned}
    \operatorname{Var}[\bar{x}(t)] &= E\left[\left(\bar{x}(t) - E[\bar{x}(t)]\right)^2\right] \\
    &= \frac{1}{N^2} E\left[\left(\sum_{k=1}^{N} n(t,k)\right)^2\right] = \frac{1}{N^2} \sum_{k=1}^{N} E\left[n(t,k)^2\right] = \frac{\sigma^2}{N}
    \end{aligned}
    $$
    For this reason, the noise amplitude averaged over $N$ trials is $1/\sqrt{N}$ times that of a single trial.
    Large-amplitude noises (e.g., eye blinks or movement artifacts) are often several orders of magnitude larger than the underlying ERP. Therefore, trials containing such artifacts should be removed before averaging. Artifact rejection can be performed manually by visual inspection or using an automated procedure based on predefined fixed thresholds (limiting the maximum EEG amplitude) or on time-varying threshold values obtained from the statistics of the trial set [22].
  - The third method consists of recording separate events related to the presence of artifacts, e.g., EOG, EMG, with subsequent analysis of their parameters and removal from the training set; separate electrodes are often allocated for recording signals carrying EOG, EMG, and EKG artifacts. Virtually all saccadic activity recorded by a set of EEG sensors arranged according to the standard 10-20 scheme can be described by a variation of the signal in a subspace $\Psi$ of small dimensionality ($D = 2\text{-}4$). This fact makes it possible to use the spatial filtering mechanism (ICA) with particular efficiency to suppress such artifacts by projecting multivariate EEG data into a subspace orthogonal to the interference subspace $\Psi$. [27]
  <img style="height:300px; float:right" src="./img/08.png"/>
  The projection matrix $P_{oc}$ is computed based on the topography matrix $B_{oc}$ of the oculographic artifact sources, estimated using independent component analysis (ICA). Through an iterative procedure, ICA finds the analysis matrix $W$ that allows representing the multivariate EEG signal $X(t)$ as a superposition of statistically independent sources (components):
  $$X(t) = \sum_{i=1}^{N} b_i z_i(t) = B z(t), \quad z(t) = W X(t), \quad B = W^{-1}$$
  Statistical independence of sources in this case means the statistical independence of the activation time courses $z_i(t)$.
  In addition to the time course, each independent component is characterized by a topography vector $b_i$. Independent components corresponding to oculographic artifacts can be easily recognized by their characteristic $b_i$ patterns with high values of elements corresponding to frontal electrodes.
  <img style="height:300px; float:right" src="./img/09.png"/>
  Automatic detection of independent components associated with eye artifacts is also possible and is carried out when a bipolar oculographic signal $o(t)$ is recorded together with the EEG. Then, for example, based on the mutual information spectrum (Ossadtchi et al., 2014) of the independent components and the oculogram, components with maximum values of this statistic can be quite reliably identified.
  Further, using the subset $I_{oc}$ of indices corresponding to independent components with topographies $b_i$ that have a characteristic oculographic signature, the topography matrix of oculographic artifacts is formed:
  $$B_{oc} = \{ b_i \}, \quad i \in I_{oc}$$
  Then the spatial filter matrix (also the projection matrix) is calculated as:
  $$P_{oc} = I - B_{oc} B_{oc}^{+}$$
  where $B_{oc}^{+}$ is the pseudoinverse matrix. The signal cleaned of oculographic artifacts is calculated as $X_{clean}(t) = P X(t)$.
  The described approach uses orthogonal projection. Alternatively, the filter matrix $P_{oc}$ can be an oblique projection matrix calculated according to the expression $P_{oc} = B_{\vec{oc}} W_{\vec{oc}}$, where the matrices on the right-hand side are obtained by removing the columns (matrix $B$) and rows (matrix $W$) with indices from the set $I_{oc}$.

#### 3.4 Information Extraction from the Signal
EEG data is a time series
$$D = \{ (x_t, y_t) \}, \quad t \in T = \{1, \dots, T\}$$
consisting of observations at $T$ different time points. Each observation contains readings from $n$ sensors $x_t \in \mathbb{R}^n$ and a label $y_t \in \mathbb{Y} = \{1, \dots, n\}$ belonging to one of the classes, characterizing the corresponding activity modes.

The original object-feature space includes non-stationary oscillatory processes occurring at various frequencies that cannot be directly interpreted by classifiers. Therefore, it is necessary to transition to an informative space of new features.

The following methods are most commonly used:

- Independent Component Analysis (ICA)
- Principal Component Analysis (PCA)
- Common Spatial Patterns (CSP)

The result of applying these methods will be a modified sample
$$D' = \{(x'_t, y'_t)\}, \quad t' \in T' = \{1, \dots, T'\}$$
with fewer objects. Such a sample is used as data for classification.

#### 3.4.1 ICA Independent Component Analysis
Independent Component Analysis (ICA) is used to identify independent sources in signals. Within the framework of the independent component model, it is assumed that each observation is a linear combination of independent random variables.
Suppose each observation $x_i$ is a linear combination of $n$ independent and non-Gaussian random variables $s_i$:

$$x_i = A s_i$$

Then the original matrix $X$ can be written as:

$$X = A S$$

The observation matrix of the random variables can be expressed through the matrix of observations of the original variables:
$$S = X A^{-1}$$

When splitting the original observations into time segments $x_i$, we have the transformed observation matrix $x'_i = x_i A^{-1}$, which is used for the feature description of a given observation segment. The matrix $A$ is computed by an iterative method. [28]


#### 3.4.2 PCA Principal Component Analysis
Principal Component Analysis is used to transform features in order to reduce dimensionality. The method is based on selecting orthogonal components of a linear transformation, each of which maximizes the variance of the projection of the observation matrix onto that component.
Let $X$ be the observation matrix. Let us find the first component:
$$w_1 = \arg\max_{w} \frac{\|X w\|^2}{\|w\|^2}$$

At each $k$-th step, compute the residual matrix:
$$\hat{X}_k = X - \sum_{s=1}^{k-1} X w_s w_s^T$$

And find the $k$-th component in the form:
$$w_k = \arg\max_{\|w\| = 1} \left\{ \| \hat{X}_k w \|^2 \right\}$$

The vectors $w \in W$ are called principal components. The transformed observation matrix can be expressed through the principal component matrix and the original observation matrix:

$$X' = X W$$

When splitting the observation matrix into observation segments $X_t$, the transformed observation matrix can be expressed similarly as $X'_t = X_t W$. This matrix is used for the feature description of the selected observation segment.


#### 3.4.3 CSP Common Spatial Patterns

Raw EEG potential data has poor spatial resolution due to volume conduction. In a simulation study [29], only half of the voltage at each electrode came from sources within a radius of 3 cm. This is a problem if the signal of interest is weak. For example, sensorimotor rhythms are suppressed by other sources that produce strong signals in the same frequency band: the alpha rhythm of the visual cortex, muscle contractions. All of this greatly complicates the identification of informative signal sources. Data-driven approaches for calculating spatiotemporal filters have proven effective.

As a demonstration of the effectiveness of applying spatial filters, Fig. 4 shows the spectra of left and right activity at the right hemispheric sensorimotor cortex. All plots are computed from the same data but using different spatial filters. While the raw channel shows one peak around 9 Hz that hardly distinguishes these two events, the bipolar and common average reference filters can slightly improve discrimination. However, the Laplacian filter and CSP filter detect a second spectral peak around 12 Hz with well-defined discrimination. In further studies, the spatial origin of the non-discriminative peak could be traced to the visual cortex, while the discriminative peak is formed by sensorimotor rhythms. Note that for many subjects, the frequency ranges of visual and sensorimotor rhythms overlap or coincide completely.

<img style="height:200px; float:right" src="./img/04.png"/>

The Common Spatial Patterns method ([30], [31]) is a method for analyzing multichannel data based on recordings from several classes (conditions). CSP forms a signal decomposition, parameterized by a matrix $W \in \mathbb{R}^{c \times c}$ ($c$ is the number of channels), which projects the signal $X \in \mathbb{R}^C$ from the original sensor space into $Z \in \mathbb{R}^c$, the virtual sensor space, as follows:

Let $X_1, X_2$ be the observation matrices for 2 classes. Let us find the filter matrix (common spatial patterns with $m$ components):

$$W^* = \arg\max_{w} \frac{\|X_1 w\|^2}{\|X_2 w\|^2}$$

If we write the covariance matrices for observations of two classes as $\Sigma_i = X_i X_i^T, \; i \in \{1, 2\}$, the problem of finding the components $w_i$ of the matrix $W$ can be written as an optimization problem:

$$\min \sum_{i=1}^{m} w_i \Sigma_2 w_i^T + \sum_{i=m+1}^{2m} w_i \Sigma_1 w_i^T$$

subject to constraints:
$$w_i (\Sigma_1 + \Sigma_2) w_i^T = 1, \quad i \in \{1, \dots, 2m\}$$
$$w_i (\Sigma_1 + \Sigma_2) w_j^T = 0, \quad i \neq j, \; i,j \in \{1, \dots, 2m\}$$

The vectors $w \in W$ are called spatial filter (pattern) vectors. For an observation segment $X_i$, the transformed observation matrix will be $Z_i = X_i W$.


In simple terms, CSP filters maximize the variance of the spatially filtered signal under one condition while minimizing it for the other condition. Since the variance of band-pass filtered signals equals the power, CSP analysis is applied to band-pass filtered signals in order to achieve effective recognition of mental states characterized by ERD/ERS effects. Fig. 5 shows the result of applying 4 CSP filters to continuous band-pass filtered EEG data. The image intervals of the right motor side are shaded green and show greater variance in the CSP:L1 and CSP:L2 filters, while during images of the left motor cortex (red shading) the variance is greater in the CSP:R1 and CSP:R2 filters.

<img style="height:300px; " src="./img/05.png"/>

Applying CSP spatial filtering together with other linear and spatial filtering methods may be unjustified [32], as it either does not lead to improvement or removes informative data on which the CSP is based.

#### 3.4.4 Covariance Matrix Comparison in Riemannian Space

EEG data can be manipulated in a convenient way through their spatial covariances; in this case, the solution of the classification task can be achieved by measuring the Riemannian distance between the covariance matrices of test epochs and the covariance matrices of training epochs [33]. Classical methods treat positive definite matrices as if they naturally lie in Euclidean space, while the natural geometry to be considered is Riemannian geometry.

A Riemannian manifold is a differentiable manifold in which the tangent space at each point is a finite-dimensional Euclidean space.
- Denote by
$$S(n) = \{ S \in M(n), \; S^T = S \}$$

the space of all $n \times n$ symmetric matrices in the space of square matrices, and denote by:

$$P(n) = \{ P \in S(n), \; P > 0 \}$$

the set of all $n \times n$ symmetric positive definite (SPD) matrices. The Riemannian distance between two SPD matrices $P_1$ and $P_2$ in $P(n)$:

$$\delta_R(P_1, P_2) = \| \operatorname{Log}(P_1^{-1} P_2) \|_F = \left[ \sum_{i=1}^{n} \log^2 \lambda_i \right]^{\frac{1}{2}}$$

where $\lambda_i$ are the real strictly positive eigenvalues of $P_1^{-1} P_2$ and $\|\cdot\|_F$ is the Frobenius norm of the matrix. The operator $\operatorname{Log}(\cdot)$ is the matrix logarithm. Given that SPD matrices are diagonalizable and invertible, $\operatorname{Log}(P)$ can be computed by diagonalizing $P$: $\operatorname{Log}(P) = V \log(D) V^{-1}$ with $\log(D)$ the logarithm of each element of $D$, where $D$ and $V$ are the diagonal matrix of eigenvalues and the matrix of eigenvectors of $P$, respectively. The geometric mean in the Riemannian sense, i.e., associated with the metric defined in the equation above, of given SPD matrices $P_1, \dots, P_m$ is defined as:

$$G(P_1, \dots, P_m) = \arg\min_{P \in P(n)} \sum_{i=1}^{m} \delta_k^2(P, P_i)$$

The shortest path between two points in the Riemannian space of SPD matrices in the domain of definition $\gamma(t), \; t \in [0, 1]$:

$$\gamma(t) = P_1^{1/2} \left( P_1^{-1/2} P_2 P_1^{-1/2} \right)^t P_1^{1/2}$$

Just like the matrix logarithm, the power of an SPD matrix can be computed using diagonalization: $P^t = V D^t V^{-1}$.

In the full Riemannian space, given a point $P \in P(n)$, for each point $P_i \in P(n)$ one can define a tangent vector $S_i \in S(n)$ such that $S_i = \dot{\gamma}(0)$, with $\gamma(t)$ the geodesic between $P$ and $P_i$. The Riemannian mapping operator $\operatorname{Log}_P : P(n) \to S(n)$ achieves the mapping $\operatorname{Log}_P(P_i) = S_i$. $T_P$, the tangent space at point $P$, is the space defined by the whole set of tangent vectors $S_i$, here $S(n)$. In this tangent space, the metric is flat and allows the use of arithmetic mean and other classical tools. The Riemannian mapping operator $\operatorname{Exp}_P(S_i) = P_i$ allows returning to the original space of SPD matrices $P(n)$ in a one-to-one mapping. Both operators play a crucial role in manipulating SPD matrices, as we shall see. Using the affine-invariant metric, we have the expressions:

$$\operatorname{Exp}_P(S_i) = P^{1/2} \operatorname{Exp}\left( P^{-1/2} S_i P^{-1/2} \right) P^{1/2}$$
$$\operatorname{Log}_P(P_i) = P^{1/2} \operatorname{Log}\left( P^{-1/2} P_i P^{-1/2} \right) P^{1/2}$$

<img style="height:200px; float:right" src="./img/10.png"/>

The mean of $m$ SPD matrices can be obtained using the concept of the tangent space. Using the Riemannian Log map algorithm, first project the entire dataset into the tangent space. In this Euclidean space, the arithmetic mean is a proper mean estimate and can be easily computed. Finally, we project the obtained arithmetic mean back into the SPD space using the Riemannian exponential mapping. After several iterations, we obtain the geometric mean of the SPD matrices.

To project the data into the tangent space, the Riemannian means $P_{\Omega}$ are computed. $P_{\Omega}$ is the point at which the tangent vectors $S_i$ will be computed; various points can be used, however, using the Riemannian mean minimizes the approximation caused by projecting the dataset into the tangent space. After projecting the data into the tangent space, it is necessary to compute various projection vectors using the Fisher LDA criterion. This is the maximization of the ratio of the between-class scatter matrix $\Sigma_b$ and the within-class scatter matrix $\Sigma_w$, and can be easily solved by the eigendecomposition of $\Sigma_w^{-1} \Sigma_b$.
As a rule, the number $K$ of selected components is small. It has been computed that all class-related information is contained in the first five components.


#### 3.5 Classification Algorithms
#### 3.5.1 LDA Fisher's Linear Discriminant Analysis

Linear Discriminant Analysis (LDA) and the related Fisher's linear discriminant are methods used in statistics and machine learning to find linear combinations of features that best separate two or more classes of objects or events. The resulting combination can be used as a linear classifier or to reduce the dimensionality of the feature space before subsequent classification.

Under the hypothesis that the covariance matrices are equal to each other, the classification algorithm takes the form:
$$a(x) = \arg\max_{y \in Y} \left( \ln(\lambda_y P_y) - \frac{1}{2} \mu_y^T \Sigma^{-1} \mu_y + x^T \Sigma^{-1} \mu_y \right)$$

or
$$a(x) = \arg\max_{y \in Y} \left( \beta_y + x^T \alpha_y \right)$$

The main advantage of the algorithm over the quadratic discriminant is the reduction of the effect of ill-conditioning of the covariance matrix with insufficient data.

For small $l_y$, the estimate
$$\Sigma_y = \frac{1}{l_y} \sum_{\substack{i=1 \\ y_i = y}}^{l} (x_i - \mu_y)(x_i - \mu_y)^T$$

will give a poor result, so even in tasks where it is known that classes have different shapes, it is sometimes beneficial to use the heuristic of Fisher's discriminant and consider the covariance matrices of all classes to be the same. This allows computing some "average" covariance matrix using the entire sample:

$$\Sigma = \frac{1}{l} \sum_{i=1}^{l} (x_i - \mu_{y_i})(x_i - \mu_{y_i})^T$$

the use of which in most cases will make the classification algorithm more stable.


#### 3.5.2 Naive Bayes Classifier

A Bayes classifier is a class of classification algorithms based on the principle of maximum a posteriori probability. For the object to be classified, the likelihood functions of each of the classes are computed, and the a posteriori probabilities of the classes are calculated from them. The object is assigned to the class for which the a posteriori probability is maximal.

It is customary to distinguish 2 stages when implementing a Bayes classifier:

- Recovering class densities from the training sample

For a given subsample of objects of class $y$, construct empirical estimates of the a priori probabilities $P_y$ and the likelihood functions $p_y(x)$.
As an estimate of the a priori probabilities, the proportion of objects of the given class in the training sample is typically taken.
Recovering densities (likelihood functions of each of the classes) is the most difficult task. The three most common approaches are: parametric, non-parametric, and mixture of probability distributions. The third approach occupies an intermediate position between the first two and, in a certain sense, is the most general.

- Building the classifier

Let for each class $y \in Y$ the a priori probability $P_y$ that an object of class $y$ appears be known, and the distribution densities $p_y(x)$ of each of the classes, also called class likelihood functions. It is required to construct a classification algorithm $a(x)$ that delivers the minimum value of the average risk functional.

The average risk is defined as the mathematical expectation of the error:

$$R(a) = \sum_{y \in Y} \sum_{s \in Y} \lambda_y P_y \mathsf{P}_{(x,y)} \bigl\{ a(x) = s \mid y \bigr\}$$

where $\lambda_y$ is the cost of error or penalty for assigning an object of class $y$ to some other class.

Theorem. The solution to this problem is the algorithm

$$a(x) = \arg\max_{y \in Y} \lambda_y P_y p_y(x)$$

The value $P\{y \mid x\} = P_y p_y(x)$ is interpreted as the a posteriori probability that object $x$ belongs to class $y$.

If the classes are equally significant, $\lambda_y P_y = \mathrm{const}(y)$, then object $x$ is simply assigned to the class with the highest distribution density value at point $x$.

The naive Bayes classifier is a special case of the Bayes classifier based on the additional assumption that objects $x \in X$ are described by $n$ statistically independent features:
$$x \equiv (\xi_1, \ldots, \xi_n) \equiv (f_1(x), \ldots, f_n(x))$$
The independence assumption means that the class likelihood functions can be represented as
$$p_y(x) = p_{y1}(\xi_1) \cdot \ldots \cdot p_{yn}(\xi_n)$$
where $p_{yj}(\xi_j)$ is the distribution density of the values of the $j$-th feature for class $y$.

#### 3.5.3 k-Nearest Neighbors Method

The nearest neighbor method is the simplest metric classifier based on assessing the similarity of objects. The object to be classified is assigned to the class to which the nearest objects in the training sample belong.

Let a training sample of object-response pairs be given:
$$X^m = \{(x_1, y_1), \dots, (x_m, y_m)\}$$
Let a distance function $\rho(x, x')$ be defined on the set of objects. This function should be a sufficiently adequate model of object similarity. The larger the value of this function, the less similar the two objects $x, x'$ are.
For an arbitrary object $u$, arrange the training sample objects $x_i$ in ascending order of distances to $u$:
$$\rho(u, x_{1;u}) \leq \rho(u, x_{2;u}) \leq \cdots \leq \rho(u, x_{m;u})$$
where $x_{i;u}$ denotes the training sample object that is the $i$-th neighbor of object $u$. Let us introduce a similar notation for the response of the $i$-th neighbor: $y_{i;u}$. Thus, an arbitrary object $u$ generates its own reordering of the sample. In its most general form, the nearest neighbor algorithm is:

$$a(u) = \arg\max_{y \in Y} \sum_{i=1}^{m} \bigl[ y_{i;u} = y \bigr] w(i, u)$$

where $w(i, u)$ is a given weight function that estimates the importance of the $i$-th neighbor for classifying object $u$. Naturally, this function is non-negative and non-increasing in $i$.

By setting the weight function differently, one can obtain different variants of the nearest neighbor method.
- $w(i, u) = [i = 1]$ &mdash; the simplest nearest neighbor method;
- $w(i, u) = [i \leq k]$ &mdash; the k-nearest neighbors method;
- $w(i, u) = [i \leq k] q^i$ &mdash; the k exponentially weighted nearest neighbors method, where $q < 1$;
- $w(i, u) = K\left(\dfrac{\rho(u, x_{i;u})}{h}\right)$ &mdash; the Parzen window method with fixed width $h$;
- $w(i, u) = K\left(\dfrac{\rho(u, x_{i;u})}{\rho(u, x_{k+1;u})}\right)$ &mdash; the variable-width Parzen window method;
- $w(i, u) = K\left(\dfrac{\rho(u, x_{i;u})}{h(x_{i;u})}\right)$ &mdash; the potential functions method, in which the window width $h(x_i)$ depends not on the object being classified but on the training object $x_i$.
Here $K(r)$ is a given non-negative monotonically non-increasing function on $[0, +\infty]$, the smoothing kernel.

#### 3.5.4 Decision Tree Method

Decision trees reproduce logical schemes that allow obtaining a final decision on the classification of an object through answers to a hierarchically organized system of questions. Moreover, the question asked at a subsequent hierarchical level depends on the answer received at the previous level.

Suppose a binary tree $T$ is used to recognize objects described by a set of features $X_1, \dots, X_n$. Each node $\nu$ of tree $T$ is associated with a predicate concerning the value of one of the features. A continuous feature $X_j$ corresponds to a predicate of the form $X_j \geq \delta_j^\nu$, where $\delta_j^\nu$ is some threshold parameter. A categorical feature $X_{j'}$ taking values from the set $M_{j'} = \{ a^{j'}_{1}, \dots, a^{j'}_{r'(j')} \}$ is associated with a predicate of the form $X_{j'} \in M_{j'}^{\nu 1}$, where $M_{j'}^{\nu 1}$ is an element of the dichotomous partition $\{ M_{j'}^{\nu 1}, M_{j'}^{\nu 2} \}$ of the set $M_{j'}$. The choice of one of the two edges leaving node $\nu$ is made depending on the value of the predicate. The recognition process ends when a terminal node (leaf) is reached. The object is assigned to a class according to the label assigned to this leaf.

- Training the classifier

Consider the recognition problem with classes $[K_1, \dots, K_L]$. Training is performed on the training sample $Set$ and includes searching for optimal threshold parameters or optimal dichotomous partitions for features $[X_1, \dots, X_n]$. In this case, the search is performed based on the requirement of reducing the average heterogeneity index in the samples generated by the desired dichotomous partition of the training sample $Set$.
The heterogeneity index is computed for an arbitrary sample $Set$ containing objects from classes $[K_1, \dots, K_L]$; for classification purposes, the following indices are used:

The Gini index is computed by the formula:

$$\gamma_g(\hat{S}) = 1 - \sum_{i=1}^{L} P_i^2$$

The misclassification index is computed by the formula:

$$\gamma_m(\hat{S}) = 1 - \max_{1 \le i \le L} P_i$$

where $P_i$ is the proportion of objects of class $K_i$ in the sample $\hat{S}$.

The indices reach their minimum value when all objects in the training sample belong to one class.

Suppose the training method uses the heterogeneity index $\gamma_*$. To assess the effectiveness of splitting the training sample $\hat{S}_t$ into disjoint subsamples $\hat{S}^l_t$ and $\hat{S}^r_t$, the reduction of the average heterogeneity index in $\hat{S}^l_t$ and $\hat{S}^r_t$ relative to $\hat{S}_t$ is used. This reduction is computed by the formula:

$$\delta(\gamma_*, \hat{S}_t) = \gamma_*(\hat{S}_t) - P_l \gamma_*(\hat{S}^l_t) - P_r \gamma_*(\hat{S}^r_t)$$

where $P_l$ and $P_r$ are the proportions of $\hat{S}^l_t$ and $\hat{S}^r_t$ in the sample $\hat{S}_t$.

At the first stage of training a binary decision tree, the optimal predicate corresponding to the root node is found. For this purpose, optimal partitions are constructed for each of the features from the set $X_1, \dots, X_n$. The feature $X_{i\max}$ with the maximum value of the index $\delta(\gamma_*, \hat{S}_t)$ is selected. The subsamples $\hat{S}^l_t$ and $\hat{S}^r_t$ defined by the optimal predicate for $X_{i\max}$ are evaluated using a stopping criterion. As a stopping criterion, the simplest criterion of reaching complete homogeneity for one of the classes can be used. If any of the samples $\hat{S}^*_t$ satisfies the stopping criterion, then the corresponding tree node is declared terminal and a class label is computed for it. If the sample $\hat{S}^*_t$ does not satisfy the stopping criterion, then a new internal node is formed, for which the tree-building process continues.

#### 3.5.5 Support Vector Machine SVM

The main idea of the method is to map the original vectors into a higher-dimensional space and find the separating hyperplane with the maximum margin in this space. Two parallel hyperplanes are constructed on either side of the hyperplane separating the classes. The separating hyperplane is the one that maximizes the distance to the two parallel hyperplanes. The algorithm operates under the assumption that the larger the difference or distance between these parallel hyperplanes, the smaller the average error of the classifier will be.

<img style="height:200px; float:right" src="./img/11.png"/>

From the point of view of classification accuracy, it is best to choose the line whose distance to each class is maximized. In other words, choose the line that best separates the classes. Such a line, and in general a hyperplane, is called the optimal separating hyperplane.

Vectors lying closest to the separating hyperplane are called support vectors. In Figure 2 they are marked in red.

Let a training sample be given:
$$(x_1, y_1), \dots, (x_n, y_n), \quad x \in \mathbb{R}^n, \; y \in \{-1, 1\}$$

The support vector method builds the classification function $F$ in the form $F(x) = \operatorname{sign}(\langle w, x \rangle + b)$,
where $\langle \cdot, \cdot \rangle$ is the dot product, $w$ is the normal vector to the separating hyperplane, and $b$ is an auxiliary parameter. Those objects for which $F(x) = 1$ fall into one class, and objects with $F(x) = -1$ into the other. The choice of exactly such a function is not accidental: any hyperplane can be specified in the form $\langle w, x \rangle + b = 0$ for some $w$ and $b$.

Further, we want to choose $w$ and $b$ so that they maximize the distance to each class. One can calculate that this distance equals $\frac{1}{\|w\|}$. The problem of maximizing $\frac{1}{\|w\|}$ is equivalent to the problem of minimizing $\|w\|^2$. Let us write all this as an optimization problem:

$$
\min_{w,b} \| w \|^2 \quad \text{s.t.} \quad y_i (\langle w, x_i \rangle + b) \ge 1, \quad i = 1, \dots, m
$$

#### 3.5.6 Multilayer Perceptron

The perceptron is one of the first models of artificial neural networks capable of solving the problem of linear separation of sets through adaptive learning of parameters. The perceptron was proposed by Frank Rosenblatt as a computing machine that models the process of human perception and became the basis of the first neurocomputer "Mark-1" (Haykin, 2008).
A perceptron consists of several sequentially connected elements (neurons) belonging to one of three types: input (Input), hidden (Hidden), and output (Output).
In a single-layer perceptron, input neurons are connected directly to output neurons, while in a multilayer perceptron they are connected through one or more hidden neurons. Hidden and output neurons transform the weighted sum of the incoming signals using a linear, threshold, or differentiable nonlinear activation function.

<img style="height:200px; " src="./img/12.png"/>

Consider a simple example of a single-layer perceptron with $m$ input signals $\{x_1, \dots, x_m\}$ and one output signal $y_k$. It is implied that the input signals act with different strengths, encoded by the corresponding coefficient $w_{ki}$, where $k$ is the index of the output neuron and $i$ is the index of the input neuron. Thus, the output neuron with index $k$ receives a weighted sum of signals at its input:

$$V_k = \sum_{i=1}^{m} w_{ki} x_i$$

Further, the obtained summator signal is transformed using the activation function $\phi(\cdot)$:

<img style="height:200px; float:right" src="./img/13.png"/>

$$y_k = \phi(V_k)$$

A threshold activation function compares the value of the summator of incoming signals with the threshold value $b_k$. If the summator value exceeds the threshold, the perceptron outputs 1; otherwise, 0.
The activation function need not be binary. In most modern examples of using artificial neural networks, a smooth differentiable function with a value range of $[0, 1]$ is used, thus allowing a more flexible estimation of the perceptron output.
A multilayer perceptron differs from a single-layer perceptron by the presence of intermediate elements between the input and output layers. At each intermediate neuron, the signals coming from the previous layer are summed and passed through an activation function similarly to the procedure described above, and then fed to the subsequent layers of the perceptron. Thus, signal propagation in a multilayer perceptron occurs in one direction, from the input layer to the output layer, through a network of intermediate activation functions.

#### 4. Optimization of Asynchronous BCI Models
#### 4.1 Problem Statement

To select optimal models for predicting motor imagery by subjects. The optimization procedure may include the following steps:
- optimization of training data collection (exclusion of external noise, electrode layout, selection of reference electrode)
- preliminary "mechanical" preprocessing of training data (activity boundaries, removal of artifact zones)
- optimization of signal frequency filtering (selection of the frequency range at which rhythm desynchronization occurs)
- selection of the signal decoding transition method (determination of the feature space for classifier training)
- selection of the optimal classification algorithm and its hyperparameters.



#### 4.2 Selected Experimental Interface

Experiment parameters:
- Method: asynchronous.
- Electrode layout: eeg 1020
- Number of channels: 32 channels
- Impedance under electrodes: <10 kOhm
- Sampling rate: 1000 Hz

<img style="height:200px; float:right" src="./img/14.png"/>

Procedure:
- Day 1:
  - Familiarize the subject with the experiment protocol, sign the informed consent form. Manual asymmetry test. SAN test (well-being, activity, mood).
  - During preparation for EEG recording, explain the motor imagery technique. Suggest various types of movements, with emphasis on imagining tactile sensations. Suggested movements: finger tapping, rotation in the wrist joint, rotation in the elbow joint. First, the variant that the subject finds comfortable (possibly invented by the subject themselves) is tested. The depth of mu rhythm depression for the subject's chosen imagined movement is checked. In case of several unsuccessful attempts &mdash; for pseudo-movement, then again for imagined movement. If even after that sufficient mu rhythm depression cannot be achieved &mdash; movements from our set are tried. During rest, the subject is asked to focus on breathing.
  - If the results are satisfactory (pronounced mu rhythm desynchronization), the first training day is ended. Otherwise, after 2 hours the experiment is terminated and continued on another day following the day 1 protocol.

- Day 2:
  - All subjects are divided into two groups. For the first group on day 2, the feedback type is visual; for the second group, tactile. On day 3, the feedback type is switched. SAN test.
  - Determination of the sensitivity threshold for tactile feedback for the specific person. Thresholds are determined by gradually increasing the vibration amplitude of the vibromotors. The operation is repeated several times. The range of threshold values is determined. During the experiment, the vibration amplitude is set at 120-150% (to be determined additionally) of the threshold value. Make sure that the vibration parameters are comfortable for the subject. Vibromotors are placed on the forearm using double-sided tape.
  - Preparation for EEG recording
  - Classifier training. 3 commands are used: rest, right hand, left hand. One series. Number of presentations for each command &mdash; 15, stimulus presentation duration &mdash; 5 sec. Interval between stimulus presentations &mdash; 3 sec. Stimuli are presented in random order. Classifier training duration &mdash; 6 minutes.
  - Checking mu rhythm desynchronization for the 3 commands
  - Testing without feedback. 3 series of 10 repetitions for each command. Stimulus presentation duration &mdash; 4.5 sec. Interval between command presentations &mdash; 3 sec. Rest of several minutes between series if necessary. Test duration &mdash; 24 minutes.
  - Explanation of feedback. Feedback is given upon correct recognition of the imagined movement by the classifier.
  - Testing with feedback. 3 series of 10 repetitions for each command. Stimulus presentation duration &mdash; 4.5 sec. Interval between command presentations &mdash; 3 sec. Rest of several minutes between series if necessary. Test duration &mdash; 24 minutes.
    - Visual feedback &mdash; a filling bar upon correct classifier response. Discretization &mdash; 500 ms.
    - Tactile feedback &mdash; short-term (200 ms) motor vibration upon correct classifier response on a 500 ms EEG window.
- Day 3:
  - Same as day 2 but with the other feedback type.
  - Data processing design. The result will be the number of correct and incorrect recognitions of imagined movements by the classifier for each feedback type, as well as the degree of mu rhythm desynchronization. Control &mdash; series without feedback, experiment &mdash; series with visual and tactile feedback.

#### 4.3 Computational Software

- Programming language: Python 2.7
- Programming approach: OOP
- Within this work, a [class library](https://github.com/thisroot/eeglab/tree/master/EEG) was developed with the following capabilities:
  - Structured organization of collection and storage of experimental data.
  - Batch verification of experimental data, allowing testing of classification models.
  - Batch physical preprocessing of data &mdash; frequency filtering, alignment of epoch durations, epoch trimming.
  - Integration with an [external library](https://www.martinos.org/mne/stable/index.html) for encephalography data processing.
  - Integration with [data analysis libraries](http://scikit-learn.org/stable/)

#### 4.4 Work Procedure

- Conduct a preliminary analysis to determine the boundaries of the system &mdash; the evaluation was performed on the data of one subject.
- Selection of hyperparameters of the selected classifiers (not performed)
- Conduct batch analysis across all subjects, selecting the best parameters obtained during the preliminary analysis and classifier hyperparameter tuning.

#### 4.4.1 Recording of Experimental Data

- For the purpose of batch data processing, a scheme for organizing the directory structure with experimental data was proposed.
- Directory structure:
   - Arbitrary name of the experiment directory `exp1`, `experiment`
   - Trial directory names with mask: `YYYYMMDD_AAA_111` => `20161105_OLT_001`
   - Test directory names (nested in each trial) `YYYYMMDD_HHMMSS` => `20161105_135703`
  - example:
    - exp1
      - 20161105_OLT_001
        - 20161105_135703
          - states.pkl &mdash; activity labels
          - data.pkl &mdash; test data
        - 20161105_140216
        - 20161105_140715
        - states_full.pkl &mdash; activity labels
        - data.pkl &mdash; training data
        - exp_info.dat (generated by the program)
      - 20161129_DBS_001
        - 20161129_173025
        - 20161129_173919
        - ...
      - series_info.dat (generated by the program)

#### 4.4.2 Formation of Experimental Data
At this stage, the experiment directory is scanned to verify the experiment for compliance with the library requirements, and statistics are also collected.

- Trial &mdash; Generation or loading of trial metadata. The first step is to create metafiles for each trial in the experiment; the script can be embedded in the model training process, or it can be generated on an already completed dataset.

   ```python
   from EEG.info import info_exp

   root = "C:\\eeg\\01exp\\"
   name = "20161210_GSH_001"

   test = info_exp(root + name)
   test.resp_name = 'Ivan Ivanov'
   test.description = 'Experiment with feedback'
   test.labels_names = [u'noise', u'left', u'right', u'rest']
   test.getinfo()

  ```

  - output

  ```python
   ==============================================================
    Experiment status:  True ; Num tests:  13
    Respondent name:  Ivan Ivanov
    Description: Experiment with feedback
    Labels_names: [ noise, left, right, rest ]
    Frequency: 1000
    ------------------------------------------------------------------
    Chanels_names:
    ------------------------------------------------------------------
    FC5        FT7        FC3        FCz        FC4        FT8
    T3         C3         Cz         T4         C4
    TP7        CP3        CPz        CP4        TP8
    FC1        FC2        FC6        P4         C5
    C1         C2         C6         P3         CP5
    CP1        CP2        CP6        POz
    ------------------------------------------------------------------
    List tests
    ------------------------------------------------------------------
    20161210_130306 20161210_130647 20161210_131416
    20161210_131726 20161210_132104
    20161210_132457 20161210_132836
    20161210_133156 20161210_133555
    20161210_133911 20161210_134231
    20161210_134600 20161210_164142

    =============================================================

    test.save()
    ```

- Experiment &mdash; Generation of experiment metadata. Instead of generating trial metafiles separately, one can generate a metafile for the entire experiment that will scan the libraries on the fly and create trial metafiles (the functionality for filling in unique data for each experiment has not yet been implemented).

  ```python
  from EEG.info import info_exp, info_series

  path = "C:\\eeg\\01exp\\"

  test = info_series(path)
  test.exp_name = "First series of experiments"
  test.getinfo()
  ```

  - output

  ```python
  =================================================================
  Name series of experiments:  First series of experiments
  Description: description
  Count experiments: 4 Successed: 3
  Num test 37 Num tests among sucessed 37
  Labels_names: [ noise, left, right, rest ]
  Frequency: 1000
  -----------------------------------------------------------------
  Chanels_names:
  ------------------------------------------------------------------
  FC5        FT7        FC3        FCz        FC4        FT8
  T3         C3         Cz         T4         C4
  TP7        CP3        CPz        CP4        TP8
  FC1        FC2        FC6        P4         C5
  C1         C2         C6         P3         CP5
  CP1        CP2        CP6        POz
  -------------------------------------------------------------------
  Unique respondents
  -------------------------------------------------------------------
  Ivan Ivanov
  ------------------------------------------------------------------
  List experiments
  ------------------------------------------------------------------
  20161105_OLT_001 20161129_DBS_001 20161209_KPS_001
  20161210_GSH_001
  ==================================================================
  ```

#### 4.4.3 Data Preprocessing

At this stage, an initial "mechanical" preprocessing of the data is performed: the duration of activities is aligned, boundary data at activity transitions are filtered out, and a standalone file is generated containing all the necessary training and test data for use in subsequent processing.
- Trial &mdash; Data alignment, mechanical filtering of artifact zones.

  ```python
  from EEG.info import info_exp
  from EEG.preprocessing import aligner_exp

  root = "C:\\eeg\\01exp\\"
  name = "20161129_DBS_001"

  test = aligner_exp(root + name)
  test.align(250,250)

  test.getinfo()
  test.save(mode = 'data')
  test.save()
  ```
  - output

  ```python
    =================================================================
  Experiment status:  True ; Num tests:  12
  Respondent name:  Ivan Ivanov
  Description: Experiment with feedback
  Labels_names: [ removed, left, right, rest ]
  Frequency: 1000
  Count train activities:  45
  Count tests activities: [ 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30 ]
  Time of activity: 4500
  ------------------------------------------------------------------
  Chanels_names:
  ------------------------------------------------------------------
  FC5        FT7        FC3        FCz        FC4        FT8
  T3         C3         Cz         T4         C4
  TP7        CP3        CPz        CP4        TP8
  FC1        FC2        FC6        P4         C5
  C1         C2         C6         P3         CP5
  CP1        CP2        CP6        POz
  ------------------------------------------------------------------
  List tests
  ------------------------------------------------------------------
  20161129_173025 20161129_173919 20161129_174505
  20161129_175011 20161129_175517
  20161129_180043 20161129_180632
  20161129_181557 20161129_182114
  20161129_182715 20161129_183224
  20161129_183740
  ==================================================================
  ```

  - One can perform alignment of the entire set of trials

  ```python
  from EEG.preprocessing import aligner_exp, aligner_series
  import pickle, os, glob

  path = "C:\\eeg\\01exp\\"
  test = aligner_series(path)
  test.align(250,250,saveas='class')

  def load(path,name):
      with open(path + '/' + name, 'rb') as input:
          data = pickle.load(input)
          return data

  test = load(path + '/' + '20161129_DBS_001','exp_data_aligned.cls')
  test.getinfo()
  ```

  - output

  ```
  =================================================================
  Experiment status:  True ; Num tests:  12
  Align status:  True
  Respondent name:  Olga Vetrova
  Description: Experiment with feedback
  Labels_names: [ removed, rest, left, right ]
  Frequency: 1000
  Count train activities:  45
  Count tests activities: [ 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30, 30 ]
  Time of activity: 4500
  Type_chanels: eeg  Montage: standard_1005
  ------------------------------------------------------------------
  Chanels_names:
  ------------------------------------------------------------------
  FC5        FT7        FC3        FCz        FC4        FT8
  T3         C3         Cz         T4         C4
  TP7        CP3        CPz        CP4        TP8
  FC1        FC2        FC6        P4         C5
  C1         C2         C6         P3         CP5
  CP1        CP2        CP6        POz
  ------------------------------------------------------------------
  List tests
  ------------------------------------------------------------------
  20161129_173025 20161129_173919 20161129_174505
  20161129_175011 20161129_175517
  20161129_180043 20161129_180632
  20161129_181557 20161129_182114
  20161129_182715 20161129_183224
  20161129_183740
  ==================================================================
  ```

#### 4.4.4 Selection of Decoding Strategy

At this stage, we choose the algorithm for decoding the prepared data. To assess quality, we use a popular classification algorithm (LDA) and the prediction quality covariance matrix.

<img src="./img/20.png"/>

  - CSP decoder
  - Mapping into the Riemannian tangent space
  - ICA decoder
  - PCA decoder

During the work, it was not possible to configure the ICA and PCA methods presented in standard libraries; perhaps these algorithms should be optimized directly for the task. Subsequently, it was decided to perform the complex optimization task based on the CSP method and the Riemannian space mapping method.



#### 4.4.5 Selection of Classifiers

At this stage, we conduct a preliminary analysis of classification algorithms and their acceptable quality in the task of classifying imagined activities.

<img src="./img/19.png"/>

In addition to the assessment quality, an important factor is the analysis of the variance of assessments for different tests.

Table 2 &mdash; Preliminary analysis of classification quality.

| Algorithm               | MAX   | MEAN   | MIN   | DISP   |
|------------------------|-------|--------|-------|--------|
| LDA                    | 1     | 0.803  | 0.567 | 0.129  |
| Naive Bayes            | 1     | 0.803  | 0.533 | 0.136  |
| k-Nearest Neighbors    | 0.967 | 0.867  | 0.767 | 0.056  |
| Decision Trees         | 0.933 | 0.786  | 0.6   | 0.096  |
| SVM                    | 1     | 0.844  | 0.666 | 0.109  |
| Neural Network         | 0.933 | 0.783  | 0.6   | 0.102  |
| Logistic Regression    | 0.967 | 0.728  | 0.6   | 0.112  |
| RVC                    | 0.967 | 0.775  | 0.367 | 0.165  |

As can be seen from the table, the best method is the k-nearest neighbors method, as it has the smallest variance with relatively high classification quality.

#### 4.4.6 Batch Analysis of Experimental Data
For batch analysis of the best method, the parameter enumeration approach was selected for the above examples:

Tests: 3 respondents with verification of 10-13 testings
Transition zone trimming between activities: 0 and 150 milliseconds
Frequency filtering: 0-20 Hz, 6-16 Hz, 10-16 Hz
Decoding: Common Spatial Patterns, Covariance matrices in Riemannian space
Classifiers: LinearDiscriminantAnalysis, GaussianNB, KNeighborsClassifier, DecisionTreeClassifier, SVC, NN, LogisticRegression

Total: 252 tests

Assessment: Assessment of the gain in the gross volume of average values across all tests from the minimum value in the selected measurement plane.

Table 3 &mdash; Optimization results:

| Plane                | Method   | Gain |
| ----------           | ------   | --------|
| Transition trimming  | 150 ms   | 4.56%  |
| Frequency filtering  | 6-16 Hz  | 10.51% |
| Frequency filtering  | 10-16 Hz | 30.96% |
| Decoder              | CSP      | 17%    |
| Classifier           | LDA      | 25.78% |
| Classifier           | SVC      | 25.5%  |
| Classifier           | NB       | 23.5%  |
| Classifier           | KN       | 22.05% |

#### 4.5 Reproduction of the Experiment

The source code of the experiment program is presented in the public repository at: https://github.com/thisroot/eeglab

#### 4.6 Conclusions
- The most important factor affecting the improvement of prediction quality is the filtering out of non-informative frequencies. In this work, a range gravitating toward the mu rhythm desynchronization frequency was selected; further improvement can be achieved by dynamically estimating individual desynchronization frequencies and narrowing the range to the calculated values.
- The best method for transitioning to a different feature space was the Common Spatial Patterns method, with a substantial gain of 17%.
- Among the classifiers, a cluster of several methods was formed with practically identical results; among them, an assessment of the variance of prediction quality should be conducted.
- The assumption of a significant improvement of the model when cutting out a certain time segment at the moment of activity change was not confirmed.

#### References
1. Karl E. Misulis; Toufic Fakhoury (2001). Spehlmann's Evoked Potential Primer. Butterworth-heinemann. ISBN 0-7506-7333-8.
2. The Human Brain in Numbers Herculano-Houzel S (2009). "The Human Brain in Numbers". NIH. 3: 31. doi:10.3389/neuro.09.031.2009. PMC 2776484 Freely accessible. PMID 19915731.
3. Tatum, W. O., Husain, A. M., Benbadis, S. R. (2008) "Handbook of EEG Interpretation" Demos Medical Publishing.
4. Nunez PL, Srinivasan R (1981). Electric fields of the brain: The neurophysics of EEG. Oxford University Press.
5. Klein, S.; Thorne, B. M. (3 October 2006). Biological psychology. New York, N.Y.: Worth. ISBN 0-7167-9922-7.
6. Tatum, William O. (2014). "Ellen R. Grass Lecture: Extraordinary EEG." Neurodiagnostic Journal 54.1: 3-21.
7. Niedermeyer, E. (1997). "Alpha rhythms as physiological and abnormal phenomena". International Journal of Psychophysiology. 26 (1-3): 31-49. doi:10.1016/S0167-8760(97)00754-X. PMID 9202993.
8. Feshchenko, Vladimir A.; Reinsel, Ruth A.; Veselis, Robert A. (2001). "Multiplicity of the alpha Rhythm in Normal Humans". Journal of Clinical Neurophysiology. 18 (4): 331-44. doi:10.1097/00004691-200107000-00005. PMID 11673699.
9. Williams J. H.G. et al. Neural mechanisms of imitation and 'mirror neuron' functioning in autistic spectrum disorder // Neuropsychologia : journal. &mdash; 2006. &mdash; Vol. 44, no. 4. &mdash; P. 610-621. &mdash; ISSN 0028-3932. &mdash; DOI:10.1016/j.neuropsychologia.2005.06.010.
10. di Pellegrino G. et al. Understanding motor events: a neurophysiological study // Experimental Brain Research : journal. &mdash; Springer-Verlag, 1992. &mdash; October (vol. 91, no. 1). &mdash; P. 176-180. &mdash; ISSN 1432-1106. &mdash; DOI:10.1007/BF00230027.
11. Rizzolatti G., Fogassi L., Gallese V. Neurophysiological mechanisms underlying the understanding and imitation of action // Nature Reviews Neuroscience : journal. &mdash; 2001. &mdash; September (vol. 2, no. 9). &mdash; P. 661-670. &mdash; ISSN 1471-003X. &mdash; DOI:10.1038/35090060.
12. Marshall P. J., Meltzoff A. N. Neural mirroring systems: Exploring the EEG mu rhythm in human infancy // Developmental Cognitive Neuroscience : journal. &mdash; 2011. &mdash; April (vol. 1, no. 2). &mdash; P. 110-123. &mdash; ISSN 1878-9293. &mdash; DOI:10.1016/j.dcn.2010.09.001.
13. Keuke M. C. et al. The role of the left inferior frontal gyrus in social perception: An rTMS study // Brain Research : journal. &mdash; 2011. &mdash; 6 April (vol. 1383). &mdash; P. 196-205. &mdash; ISSN 0006-8993. &mdash; DOI:10.1016/j.brainres.2011.01.073.
14. Pineda J. A. The functional significance of mu rhythms: Translating "seeing" and "hearing" into "doing" // Brain Research Reviews. &mdash; 2005. &mdash; Vol. 50. &mdash; P. 57-68. &mdash; ISSN 0165-0173. &mdash; DOI:10.1016/j.brainresrev.2005.04.005.
15. Ulloa E. R., Pineda J. A. Recognition of point-light biological motion: mu rhythms and mirror neuron activity // Behavioural Brain Research : journal. &mdash; 2007. &mdash; 2 November (vol. 183, no. 2). &mdash; P. 188-194. &mdash; DOI:10.1016/j.bbr.2007.06.007. &mdash; PMID 17658625.
16. Cheng Y. et al. Gender Differences in the Mu Rhythm of the Human Mirror-Neuron System // PLoS One. &mdash; 2008. &mdash; 7 March (vol. 3, no. 5). &mdash; P. e2113. &mdash; DOI:10.1371/journal.pone.0002113. &mdash; PMID 18461176.
17. Palau-Baduell M., Valls-Santasusana A., Salvadó-Salvadó B. Autism spectrum disorders and mu rhythm. A new neurophysiological view // Revista de Neurología. &mdash; 2011. &mdash; 1 March (vol. 52, no. 1). &mdash; P. 141-146. &mdash; PMID 21365596.
18. Sinigaglia C., Rizzolatti G. Through the looking glass: Self and others // Consciousness and Cognition : journal. &mdash; 2011. &mdash; March (vol. 20, no. 1). &mdash; P. 64-74. &mdash; ISSN 1053-8100. &mdash; DOI:10.1016/j.concog.2010.11.012.
19. Pfurtscheller G., Christa N. EEG-Based Brain-Computer Interfaces // Niedermeyer's Electroencephalography: Basic Principles, Clinical Applications, and Related Fields / edited by D. L. Schomer, H. L. S. Fernando. &mdash; 6th. &mdash; Philadelphia, Pa.: Lippincott Williams & Wilkins, 2010. &mdash; P. 1227-1236. &mdash; 668 p. &mdash; ISBN 978-0-7817-8942-4.
20. Pfurtscheller G., McFarland D. J. BCIs that use sensorimotor rhythms // Brain-computer interfaces: principles and practice / edited by J. R. Wolpaw, E. W. Wolpaw. &mdash; Oxford: Oxford University Press, 2012. &mdash; P. 227-240. &mdash; 400 p. &mdash; ISBN 9780195388855.
21. Luck, Steven J. (2005). An Introduction to the Event-Related Potential Technique. The MIT Press. ISBN 0-262-12277-4.
22. "ERP_REJECT, rejection of outlier trials from ERP studies". Matlab File Exchange. Retrieved December 30, 2011.
23. Srinivasan, Ramesh (1999). "Methods to Improve the Spatial Resolution of EEG". International Journal. 1 (1): 102-11.
24. "Guideline Seven: A Proposal for Standard Montages to Be Used in Clinical EEG". Journal of Clinical Neurophysiology. 11 (1): 30-6. doi:10.1097/00004691-199401000-00008. PMID 8195424.
25. Niedermeyer E.; da Silva F.L. (2004). Electroencephalography: Basic Principles, Clinical Applications, and Related Fields. Lippincott Williams & Wilkins. ISBN 0-7817-5126-8.
26. Aurlien, H; Gjerde, I.O; Aarseth, J.H; Eldøen, G; Karlsen, B; Skeidsvoll, H; Gilhus, N.E (2004). "EEG background activity described by a large computerized database". Clinical Neurophysiology. 115 (3): 665-73. doi:10.1016/j.clinph.2003.10.019. PMID 15036063.
27. A.E. Ossadtchi, K. Volkova, E. Okorkova, M. Lebedev "System for recording and decoding bioelectrical activity of the human brain and muscles" National Research University "Higher School of Economics", Moscow, 2015.
28. A. Hyvärinen, A. Hyvärinen, E. Oja, and E. Oja, "Independent component analysis: algorithms and applications," Neural networks : the official journal of the International Neural Network Society, vol. 13, no. 4-5, pp. 411-30, 2000.
29. Paul L. Nunez, Ramesh Srinivasan, Andrew F. Westdorp, Ranjith S. Wijesinghe, Don M. Tucker, Richard B. Silberstein, and Peter J. Cadusch. EEG coherency I: statistics, reference electrode, volume conduction, Laplacians, cortical imaging, and interpretation at multiple scales. Electroencephalogr. Clin. Neurophysiol., 103:499-515, 1997.
30. Keinosuke Fukunaga. Introduction to statistical pattern recognition. Academic Press, Boston, 2nd edition, 1990.
31. Z. J. Koles. The quantitative extraction and topographic mapping of the abnormal components in the clinical EEG. Electroencephalogr. Clin. Neurophysiol., 79(6):440-447, 1991.
32. Optimizing Spatial Filters for Robust EEG Single-Trial Analysis. Benjamin Blankertz, Ryota Tomioka, Steven Lemm, Motoaki Kawanabe, Klaus-Robert Müller.
33. Riemannian geometry applied to BCI classification. Alexandre Barachant, Stephane Bonnet, Marco Congedo, Christian Jutten.
