# See inside CNNs

What does a convolutional neural network see? Short notebooks with minimal PyTorch code, one idea in each, and a free interactive course that explains them.

## 🚀 Take the free course: [ibrahimsobh.github.io/see-inside-cnn](https://ibrahimsobh.github.io/see-inside-cnn/)

Eight lessons, one for each notebook, with demos that you control beside the notebook's own code. Pass the final quiz to get a free certificate.

✅ Free · no sign-up · runs in your browser · about 3.5 hours

[![One result from each notebook: saliency maps, neurons, content, DeepDream, GAP, Grad-CAM, fooling and style transfer](images/collage.jpg)](https://ibrahimsobh.github.io/see-inside-cnn/)

By [Ibrahim Sobh](https://www.linkedin.com/in/ibrahim-sobh-phd-8681757/)

## The notebooks and their lessons

| | Notebook | Question | Course | Colab |
|---|---|---|---|---|
| 01 | [Saliency maps](01_saliencymaps.ipynb) | Which pixels matter most for the network's answer? | [Lesson 1](https://ibrahimsobh.github.io/see-inside-cnn/#saliency) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/01_saliencymaps.ipynb) |
| 02 | [What does a neuron respond to most?](02_optimize_image_wrt_neuron.ipynb) | What kind of image excites a chosen neuron? | [Lesson 2](https://ibrahimsobh.github.io/see-inside-cnn/#neurons) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/02_optimize_image_wrt_neuron.ipynb) |
| 03 | [What does each layer remember?](03_optimize_image_wrt_content.ipynb) | Can we rebuild an image from the activations of one layer? | [Lesson 3](https://ibrahimsobh.github.io/see-inside-cnn/#layers) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/03_optimize_image_wrt_content.ipynb) |
| 04 | [DeepDream](04_deep_dream.ipynb) | What happens if the network exaggerates what it sees? | [Lesson 4](https://ibrahimsobh.github.io/see-inside-cnn/#deepdream) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/04_deep_dream.ipynb) |
| 05 | [Global Average Pooling (GAP)](05_gap_visualization.ipynb) | Can we design a network that shows where it finds each class? | [Lesson 5](https://ibrahimsobh.github.io/see-inside-cnn/#gap) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/05_gap_visualization.ipynb) |
| 06 | [Grad-CAM](06_grad_cam.ipynb) | Which region of the image led to a given class? | [Lesson 6](https://ibrahimsobh.github.io/see-inside-cnn/#gradcam) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/06_grad_cam.ipynb) |
| 07 | [Fool the network](07_fool_the_network.ipynb) | Can a change that we cannot see change the answer? | [Lesson 7](https://ibrahimsobh.github.io/see-inside-cnn/#fooling) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/07_fool_the_network.ipynb) |
| 08 | [Neural style transfer](08_style_transfer.ipynb) | Can we show the content of one image in the style of another? | [Lesson 8](https://ibrahimsobh.github.io/see-inside-cnn/#style) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IbrahimSobh/see-inside-cnn/blob/master/08_style_transfer.ipynb) |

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
## 🎞️ Presenting it? Use the slides: [ibrahimsobh.github.io/see-inside-cnn/slides.html](https://ibrahimsobh.github.io/see-inside-cnn/slides.html)

**26 slides** that follow the course, with speaker notes, for teachers, trainers and anyone giving a talk on CNNs.

⌨️ **←** / **→** move · **N** speaker notes · **T** light or dark · **F** full screen

📄 **[Download the slides as PDF](https://ibrahimsobh.github.io/see-inside-cnn/see-inside-cnn-slides.pdf)** (26 pages, without the speaker notes)

[![Slide 20, "A change you cannot see can change the answer": a photo of two cats that VGG16 calls "Egyptian cat" with 87.2%, the tiny change magnified 10 times, and the changed photo, which looks the same but is called "desktop computer" with 72.9%](images/slides-preview.png)](https://ibrahimsobh.github.io/see-inside-cnn/slides.html)

---
## 🎓 Free certificate

The final quiz has 12 questions. Answer 10 or more correctly to get a certificate with your name, as an image or a PDF. Your name stays in your browser and is not sent anywhere.

![Sample certificate of completion for See Inside CNNs, with the learner's name, the date and the course provider's signature](images/certificate-sample.png)

---
## How to run

Click an "Open in Colab" button, then choose Runtime > Run all. A GPU is faster, but the notebooks also run on a CPU.

Tested in Google Colab in December 2026, with PyTorch 2.14.

The original Keras version (2020) is in the branch [keras-2020](https://github.com/IbrahimSobh/see-inside-cnn/tree/keras-2020).

## License

The code is under the [MIT License](LICENSE). The sample images belong to their owners.
