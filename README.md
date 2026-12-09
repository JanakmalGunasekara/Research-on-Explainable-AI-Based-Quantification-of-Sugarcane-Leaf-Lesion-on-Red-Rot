# Research-on-Explainable-AI-Based-Quantification-of-Sugarcane-Leaf-Lesion-on-Red-Rot
This research investigates whether the visible extent of these lesions can be measured consistently from leaf photographs and used as a potential indicator of an infected leaf’s contribution to red rot inoculum pressure. 

Red rot, caused by the fungus Colletotrichum falcatum, is a major disease of sugarcane. Visible lesions on the leaf midrib
may support fungal sporulation and the subsequent movement of conidia within a crop. This research investigates whether
the visible extent of these lesions can be measured consistently from leaf photographs and used as a potential indicator of
an infected leaf’s contribution to red rot inoculum pressure. The proposed workflow has a measurement-based teacher
stage and a lightweight student-classifier stage. A Mask R-CNN model identifies the leaf and lesion regions. The length of
the largest connected visible lesion is expressed in leaf-widths, and a full-width gate rejects photographs for which the leaf
width cannot be measured reliably. Grade boundaries are calibrated against the assessment of a plant pathology expert and
then fixed before the wider photograph collection is graded. The annotated segmentation dataset contains 2,280 image
files and 5,995 object annotations. Near-duplicate photographs are grouped before splitting to reduce data leakage. Four
ImageNet-pretrained lightweight classification architectures—MobileNetV3-Large, MobileNetV3-Small, EfficientNet-B0
and ResNet-18—are trained and compared. MobileNetV3-Large is selected using validation macro-F1 and inference
time. It achieves a validation macro-F1 of 0.913 and a weighted kappa of 0.955. On the held-out test set, its predictions
agree exactly with the measurement pipeline for 90.8% of photographs, while 98.7% fall within one grade of the pipeline
reference. The measurement approach records median relative errors of approximately 2.0% for leaf width and 5.8% for the
largest lesion length. Temperature scaling, a review flag and Grad-CAM explanations are incorporated into the prototype.
The results demonstrate the feasibility of image-based lesion-extent grading, but do not establish a direct relationship with
viable spore counts or field-level inoculum pressure; these require independent expert and field validation.
