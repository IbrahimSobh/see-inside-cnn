# See inside CNNs

What does a convolutional neural network see? Short notebooks with minimal PyTorch code, one idea in each.

![One result from each notebook: saliency maps, neurons, content, DeepDream, GAP, Grad-CAM, fooling and style transfer](images/collage.jpg)

By [Ibrahim Sobh](https://www.linkedin.com/in/ibrahim-sobh-phd-8681757/)

| | Notebook | Question | |
|---|---|---|---|
| 01 | [Saliency maps](01_saliencymaps.ipynb) | Which pixels matter most for the network's answer? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/01_saliencymaps.ipynb) |
| 02 | [What does a neuron respond to most?](02_optimize_image_wrt_neuron.ipynb) | What kind of image excites a chosen neuron? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/02_optimize_image_wrt_neuron.ipynb) |
| 03 | [What does each layer remember?](03_optimize_image_wrt_content.ipynb) | Can we rebuild an image from the activations of one layer? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/03_optimize_image_wrt_content.ipynb) |
| 04 | [DeepDream](04_deep_dream.ipynb) | What happens if the network exaggerates what it sees? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/04_deep_dream.ipynb) |
| 05 | [Global Average Pooling (GAP)](05_gap_visualization.ipynb) | Can we design a network that shows where it finds each class? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/05_gap_visualization.ipynb) |
| 06 | [Grad-CAM](06_grad_cam.ipynb) | Which region of the image led to a given class? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/06_grad_cam.ipynb) |
| 07 | [Fool the network](07_fool_the_network.ipynb) | Can a change that we cannot see change the answer? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/07_fool_the_network.ipynb) |
| 08 | [Neural style transfer](08_style_transfer.ipynb) | Can we show the content of one image in the style of another? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/08_style_transfer.ipynb) |

## The main idea

In training, we compute the gradient of the loss with respect to the **weights**, and we change the weights.

Most of these notebooks do the opposite. The weights stay fixed, and we compute the gradient with respect to the **image**:

- **01** only looks at this gradient.
- **02, 03, 04, 07 and 08** use it to change the image, step by step.
- **06** uses the gradient with respect to the last feature maps.
- **05** needs no gradient to make its heatmaps. The network is designed to show them.

All notebooks use a pre-trained VGG16, except 05, which trains a small network on CIFAR-10.

---
## 01 Saliency maps

Compute the gradient of the class score with respect to the image, with one backward pass. Bright pixels are the ones to which the score is most sensitive.

![Saliency maps](images/01_saliency.jpg)

Paper: [Deep Inside Convolutional Networks](https://arxiv.org/abs/1312.6034)

---
## 02 What does a neuron respond to most?

Start with random noise and change the image to make one neuron more active. Early layers respond to colors and lines. Deeper layers respond to more complex patterns.

![What does a neuron respond to most?](images/02_neuron.jpg)

---
## 03 What does each layer remember?

Start with random noise and change it until it gives the same activations as a real image. The image rebuilt from the last layer looks almost like noise to us, but the network still sees a Labrador.

![What does each layer remember?](images/03_content.jpg)

---
## 04 DeepDream

Start with a photo and change it to make a whole layer more active: "Whatever you see here, show me more of it."

![DeepDream](images/04_deep_dream.jpg)

Article: [Inceptionism](https://research.google/blog/inceptionism-going-deeper-into-neural-networks/)

---
## 05 Global Average Pooling (GAP)

The last convolution layer has one map per class, and the score of a class is the average of its map. So each map is also a heatmap.

![Global Average Pooling (GAP)](images/05_gap.jpg)

Paper: [Network In Network](https://arxiv.org/abs/1312.4400)

---
## 06 Grad-CAM

Weight the last feature maps by the gradient of the class score. It is the same photo, but the heatmap changes with the class: first the dog, then the cat.

![Grad-CAM](images/06_grad_cam.jpg)

Paper: [Grad-CAM](https://arxiv.org/abs/1610.02391)

---
## 07 Fool the network

Change the image very slightly, in the direction that brings the prediction closer to a wrong class. High confidence does not mean a correct answer.

![Fool the network](images/07_fooling.jpg)

Paper: [Explaining and Harnessing Adversarial Examples](https://arxiv.org/abs/1412.6572)

---
## 08 Neural style transfer

Change the image to match the content of a photo and the style of a painting at the same time.

![Neural style transfer](images/08_style_transfer.jpg)

Paper: [A Neural Algorithm of Artistic Style](https://arxiv.org/abs/1508.06576)

---
## How to run

Click an "Open in Colab" button, then choose Runtime > Run all. A GPU is faster, but the notebooks also run on a CPU.

Tested in Google Colab in December 2026, with PyTorch 2.14.

The original Keras version (2020) is in the branch [keras-2020](https://github.com/IbrahimSobh/see-inside-cnn/tree/keras-2020).

## License

The code is under the [MIT License](LICENSE). The sample images belong to their owners.
