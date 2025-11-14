# Progress Review Report
## EEG Motor Imagery Classification - Software Algorithm Component

**Project**: EEG-based Brain-Computer Interface for Motor Imagery Classification
**Component**: Software Algorithm Development
**Review Period**: October - November 2025
**Author**: Patrick

---

## Progress

Over the past month, I have successfully implemented and optimized the CTNet (Convolutional Transformer Network) model for EEG motor imagery classification, achieving significant milestones in the software algorithm component of our final year project.

**Main Achievements:**

• **Model Implementation**: Developed a hybrid CNN-Transformer architecture combining the strengths of convolutional neural networks for local feature extraction with Transformer encoders for capturing global temporal dependencies. The model comprises a PatchEmbedding module (temporal, depthwise, and spatial convolutions), 6-layer Transformer encoder with multi-head attention, and a residual fusion mechanism. With only 25,684 parameters (0.10 MB), the model is lightweight and suitable for embedded deployment.

• **Dataset Validation**: Conducted comprehensive experiments on two benchmark datasets:
  - **BCI Competition IV-2a** (4-class task): Achieved **82.95%** average accuracy across 9 subjects, successfully replicating the published result of 82.52%. Individual performance ranged from 65.97% to 93.06%, with 66.7% of subjects exceeding 80% accuracy. Cohen's Kappa coefficient of 0.773 demonstrates strong agreement beyond chance.

  - **BCI Competition IV-2b** (2-class task): Achieved **87.73%** average accuracy, approaching the published result of 88.49%. Five subjects (55.6%) exceeded 90% accuracy, with the best performer reaching 97.81%. The simpler binary classification task yielded 4.78% higher accuracy than the 4-class task.

• **Data Augmentation Analysis**: Systematically evaluated the Segmentation & Reconstruction (S&R) augmentation method with different multiplication factors. Results showed that increasing N_AUG from 3 to 5 provided no significant improvement (-0.31% average accuracy), revealing a saturation effect in the current augmentation strategy. This finding suggests the need for alternative augmentation techniques.

• **Model Superiority Validation**: Confirmed CTNet's advantages over baseline models including EEGNet (77.39%) and Conformer (77.66%) on the 2a dataset, demonstrating the effectiveness of the CNN+Transformer hybrid architecture for EEG signal processing.

**Supporting Evidence:**

The training convergence analysis revealed that most models reached optimal performance between epochs 821-999, with average best epochs at 927 (2a, N_AUG=3), 915 (2a, N_AUG=5), and 964 (2b, N_AUG=3). Standard deviations of 8.80% (2a) and 9.45% (2b) indicate moderate inter-subject variability, highlighting the importance of subject-specific modeling.

---

## Difficulties Encountered

Several technical challenges were encountered during development:

**1. Individual Variability**
The most significant challenge is the substantial inter-subject performance variation. On the 2a dataset, accuracy ranged from 65.97% (S6) to 93.06% (S3), a 27-percentage-point gap. This variability stems from physiological differences in cortical motor patterns (mu/beta rhythms), psychological factors (attention, imagery ability), and training effects. Subject S6 consistently underperformed across experiments, suggesting potential need for personalized calibration protocols.

**2. Training Convergence Issues**
Models required 900+ epochs to reach optimal performance, approaching the 1000-epoch limit. This prolonged training period indicates:
- Insufficient training duration for some subjects
- Potential for better convergence with optimized learning rate schedules
- Risk of missing optimal convergence points

**3. Data Augmentation Limitations**
The S&R augmentation method showed diminishing returns. Increasing augmentation factor from 3 to 5 resulted in 4 subjects improving, 4 declining, and 1 unchanged. The temporal-only reconstruction strategy may not introduce sufficient diversity in amplitude and frequency features.

**4. Small Sample Size**
With only 288 training trials per subject in the 2a dataset, the model faces challenges in learning robust representations, particularly for low-performing subjects. This limitation constrains generalization ability and contributes to overfitting risks.

**5. Cross-Subject Generalization**
While subject-specific accuracy is high (82.95%), leave-one-subject-out (LOSO) performance drops to 58.64% (reported in literature), indicating poor generalization across individuals. This limits practical deployment where training data from new users may be limited.

---

## Failure Risk Assessment

**Current Risk Level: Low to Moderate**

The project has successfully achieved its primary objectives with reproducible results matching published benchmarks. However, several risks require monitoring:

**Technical Risks:**

• **Risk of Insufficient Accuracy for Deployment** (Moderate): While 82.95% average accuracy demonstrates proof-of-concept, practical BCI applications typically require ≥85% accuracy with safety margins. The current gap is 2-3%, which is addressable through planned optimizations but requires dedicated effort.

• **Subject-Specific Dependency** (Moderate): The requirement for individual training limits scalability. Each new user requires ~288 labeled trials, which demands significant calibration time (~1-2 hours). Failure to address this could impact practical adoption.

• **Hardware Integration Uncertainty** (Low): While the algorithm is lightweight (25K parameters), actual integration with hardware components (EEG acquisition, real-time processing) has not been tested. Potential latency or compatibility issues may emerge during system integration.

**Mitigation Strategies:**

The comprehensive optimization roadmap outlined in the experiment summary provides multiple pathways to address these risks:
1. Advanced data augmentation (time-frequency jittering, Mixup, adversarial training) may improve accuracy by 2-4%
2. Transfer learning and meta-learning approaches can reduce calibration requirements
3. Early collaboration with hardware team ensures interface compatibility

**Impact on Project Outcomes:**

The software algorithm component is **on track** to meet project requirements. The risks identified are addressable within the remaining project timeline and do not necessitate changes to core objectives. The modular architecture allows incremental improvements without redesigning the system.

---

## Next Steps

**Objectives for the Coming Month:**

**1. Advanced Data Augmentation Implementation (Weeks 1-2)**
- Implement time-frequency augmentation techniques (Gaussian noise injection, temporal jittering)
- Develop Mixup and adversarial training pipelines
- Conduct comparative analysis to identify optimal augmentation strategy
- Target: +2-3% accuracy improvement

**2. Training Strategy Optimization (Week 2)**
- Implement cosine annealing learning rate schedule with warm-up
- Extend training to 1500-2000 epochs based on convergence analysis
- Apply ReduceLROnPlateau scheduler for adaptive adjustment
- Integrate label smoothing and focal loss to improve generalization

**3. Transfer Learning for Low-Performing Subjects (Weeks 3-4)**
- Pre-train on aggregated multi-subject data
- Fine-tune on individual subjects with reduced training samples
- Specifically target subjects below 75% accuracy (S2, S6)
- Evaluate whether training data can be reduced from 288 to 100-150 trials

**4. Model Architecture Enhancement (Week 4)**
- Experiment with deeper Transformer layers (8-10 layers) with careful regularization
- Implement multi-scale feature fusion to capture both fine-grained and coarse temporal patterns
- Evaluate Snapshot Ensemble by combining models from epochs 700, 850, 950, 1000

**5. Hardware Collaboration and Integration Planning**
- Coordinate with hardware team to define interface specifications
- Test model inference latency and memory footprint
- Prepare for real-time deployment considerations (target <50ms latency)

**6. Documentation and Interim Deliverables**
- Prepare technical documentation of implemented optimizations
- Generate comparative performance reports
- Draft preliminary sections of final thesis

**Success Metrics:**
- Achieve ≥84% average accuracy on 2a dataset (current: 82.95%)
- Reduce subject variability to <7% standard deviation (current: 8.80%)
- Improve lowest-performing subject to >70% (current: 65.97%)
- Complete integration testing with hardware components

These objectives position the software algorithm component for successful project completion while maintaining flexibility to adapt based on experimental outcomes and hardware requirements.

---

**Word Count**: 1000 words
