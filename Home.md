One-Page Plan – Adversarial Training
Name Art Jorstad Olson
Course IDATG2208 – Machine Learning11.08.2026
Student no. 502559 
Paper:
Hou, Z., Gao, W., & Liu, X. (2026, April). Fine-Grained Iterative Adversarial Attacks with Limited Computation Budget. In International Conference on Learning Representations (Vol. 2026, pp. 75235-75250). https://arxiv.org/pdf/2510.26981

Book (Chapter 12)
Géron, A. (2025). Hands-on machine learning with Scikit-Learn and PyTorch. O’Reilly Media. https://www.oreilly.com/library/view/-/9798341607972 

1. Paper–book connection. 

Careful construction and packing of data-structures, i.e.; making use of sparse-tensors, tensor-arrays, ragged tensors, string tensors, queues allow for customized training alogrithms. Custom components are mapped to the model. For example, a custom loss function. 
Custom activation functions, initializers, regularizers and constraints throughout a model can be defined at the functional level. Subclasses define custom hyperparameters.

The paper presents "a fine-grained control mechanism that selectively recomputes layer activations across both iteration-wise and layer-wise levels".In the case of this paper the thresholds for "anomaly" losses are earmarked as vulnerability performance targets for adversarial training.  Adversarial training requires evaluation of the performance of  a special hold-out set. Perturbed versions of the held-out test images are in turn used to measure adversarial accuracy. Changes designed to make the model misclassify the image are to be collected from some hold-out test splits that isolate a subset of misclassified images. Then the adversarial hold-out set can be compared in performance to a clean optimized set. 


I anticipate the handling and procedures of splitting and labeling adversarial hold outs, making use of custom loss functions and precision metrics and more targeted streaming metric thresholds in a way that gives extra weight to the anomalies that can produce the best adversary. (p.417, Géron). The book chapter 12 goes into more about custom metrics, layers and activation functions. An adversarial test architecture such as described in the article is built of these methods, but is a strategy only briefly mentioned in the book.  

FGSM and PGD attacks, adversarial training,forward and backward cost 

CIFAR-10 
CIFAR-100 Training images: (50000, 32, 32, 3)  (dataset loaded and verified 11.9.26)
CIFAR-100 Test images: (10000, 32, 32, 3

SVHN is a dataset of photographed digits compiled from a significantly harder, unsolved, real world settings (recognizing digits and numbers in natural scene images). SVHN is obtained from house numbers in Google Street View images. Images are cropped to a relevant sample area, but skew, focus, color, type arrangement, image quality all vary and there can be distracting digits to the sides of the digit of interest. 

SVHN Training images: (73257, 32, 32, 3) (dataset loaded and verified 11.9.26)
SVHN Test images: (26032, 32, 32, 3)

4. First reproduction goal (E) for 15.11.26  Reproduce on Dataset 1(CIFAR-100): One standard and one adversarially trained ResNet-18 (e.g. from RobustBench). Compare full PGD, early-stopped PGD and Spiking-PGD at equal compute, at ε = 8/255  

[chris-hzc/spiking_attack: [ICLR 2026] Fine-Grained Iterative Adversarial Attacks with Limited Computation Budget — Spiking-PGD: stronger attacks & cheaper adversarial training under a fixed compute budget](https://github.com/chris-hzc/spiking_attack) 

PGD - projected gradient descent

%pip install git+https://github.com/RobustBench/robustbench.git > Successfully installed autoattack-0.1 gdown-5.1.0 geotorch-0.4.0 robustbench-1.1 torchdiffeq-0.2.5 

https://github.com/Artomic2020/IDATG2208_Adversarial_learning.git

[MLproject.ipynb - Colab](https://colab.research.google.com/drive/159B21_mVqNqbPNWQdy1J2hRLMhqSNZyq#scrollTo=4Z3xeoJXpIHp) 

International Conference on Learning Representations. (2026). ICLR 2027 author guide. https://www.iclr.cc/Conferences/2027/AuthorGuidelines 

International Conference on Learning Representations. (n.d.). Master-Template: Template and style files for ICLR [Computer software]. GitHub. https://github.com/ICLR/Master-Template
