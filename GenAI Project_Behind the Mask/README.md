# Behind the Mask

The goal of this project is to develop a Generative AI (GenAI) model that takes an
image of a person wearing a mask as input and generates a predicted image of the
person without the mask. The objective is to remove only the mask while preserving the
person&#39;s other facial features, background, and surrounding objects as unchanged as
possible. This task is known as Image-to-Image Translation.

The project uses a CycleGAN (Cycle-Consistent Generative Adversarial Network),
a GenAI model, to transform masked images into images without masks. CycleGAN
learns from two separate datasets: one containing masked images and another
containing unmasked images. Unlike traditional approaches, this method does not
require paired images of the same individuals with and without masks.
